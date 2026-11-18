# Audit: Missing image carrier crashes the image annotation viewer

**Date:** 2026-10-22
**Scope:** `rso:EX_Digital_Image` resources lacking `crmdig:L60i_is_documented_by/crmdig:L11_had_output`
**Tool:** SPARQL against `https://veniss.net/sparql` (Blazegraph, **production**), via `curl` with the
credentials in `.env`, run with explicit user approval (the `mcp-sparql` server was not available).
**Writes performed:** 1 `INSERT DATA` (3 triples), approved by the user for a single image.

Prefixes used throughout:
```sparql
PREFIX crm:    <http://www.cidoc-crm.org/cidoc-crm/>
PREFIX rso:    <http://www.researchspace.org/ontology/>
PREFIX rs:     <http://www.researchspace.org/ontology/>
PREFIX crmdig: <http://www.cidoc-crm.org/extensions/crmdig/>
```

## Symptom
Opening a visual representation from a Source form ("Image view / annotations" in
`rsp:FormAssetSidebar`) fails with:
```
Uncaught (in promise) TypeError: can't access property "value", s is undefined
    queryIIIFImageOrRegion ImageAnnotationService.ts:113
```
Reported on `https://veniss.net/resource/source/c1dee2e6-9679-11ed-bc19-3a5becfe4abd`.

## Root cause
ResearchSpace `src/main/web/data/iiif/ImageAnnotationService.ts`, line 113:
```ts
carrierImageIRI: carrierImageIRI.value
```
`carrierImageIRI` comes from an `OPTIONAL` in `IMAGE_REGION_INFO_QUERY`:
```sparql
?__iri__ a rs:EX_Digital_Image .
OPTIONAL { ?__iri__ crmdig:L60i_is_documented_by/crmdig:L11_had_output ?carrierImageIRI . }
```
The code null-checks `type` and `imageID` but not `carrierImageIRI`. An image whose file is
linked only via Model A (`crm:P1_is_identified_by/rso:PX_has_file_name`) resolves an image ID
through our `rsp:IIIFConfig` pattern (thumbnails work) but has no carrier, so the viewer crashes.

**Upstream fix (not applied):** `carrierImageIRI: carrierImageIRI?.value` in ResearchSpace.

## Diagnostics (read-only)

### Affected image on the reported source
| link | image | file (Model A) | carrier (Model B) |
|---|---|---|---|
| `rso:PX_has_main_representation` | `…/c1dee2e6-9679-11ed-bc19-3a5becfe4abd/visual_representation` | `7267595081163302894_1650_ASVe_MiscMappe_dis825.jpg` | _none_ |

The image lives in the Source's form graph
`https://veniss.net/resource/source/c1dee2e6-9679-11ed-bc19-3a5becfe4abd/container/context`.

### Reference: a working image (created by the RS Image form)
```
<img> crmdig:L60i_is_documented_by <img/digitization_process> .
<img/digitization_process> a crmdig:D2_Digitization_Process ;
                           crmdig:L11_had_output <…/EX_File/<fileName>> .
```

### Census
| | before | after |
|---|---|---|
| `rso:EX_Digital_Image` total | 2218 | 2218 |
| Missing carrier (viewer crashes) | 466 | **465** |
| …with a Model A `EX_File` usable for repair | 459 | 458 |
| …with more than one Model A `EX_File` | 0 | 0 |
| …with no file at all (orphans) | 7 | 7 |

```sparql
SELECT (COUNT(DISTINCT ?img) AS ?n) WHERE {
  ?img a rso:EX_Digital_Image
  FILTER NOT EXISTS { ?img crmdig:L60i_is_documented_by/crmdig:L11_had_output ?c }
}
```

## Change executed

**Target:** `https://veniss.net/resource/source/c1dee2e6-9679-11ed-bc19-3a5becfe4abd/visual_representation` only.

Pre-checks (all passed):
- Dry run returned exactly 1 row (one `EX_File`, no duplicates).
- `…/visual_representation/digitization_process` IRI was unused.
- `EX_File` node exists: `rso:PX_has_file_name "7267595081163302894_1650_ASVe_MiscMappe_dis825.jpg"`, `image/jpeg`.

The triples were written to a **dedicated graph**, not the Source's form graph, so a later save
of the Source form does not wipe them.

```sparql
PREFIX crmdig: <http://www.cidoc-crm.org/extensions/crmdig/>
INSERT DATA {
  GRAPH <https://veniss.net/resource/source/c1dee2e6-9679-11ed-bc19-3a5becfe4abd/visual_representation/digitization_process/context> {
    <https://veniss.net/resource/source/c1dee2e6-9679-11ed-bc19-3a5becfe4abd/visual_representation>
        crmdig:L60i_is_documented_by <https://veniss.net/resource/source/c1dee2e6-9679-11ed-bc19-3a5becfe4abd/visual_representation/digitization_process> .
    <https://veniss.net/resource/source/c1dee2e6-9679-11ed-bc19-3a5becfe4abd/visual_representation/digitization_process>
        a crmdig:D2_Digitization_Process ;
        crmdig:L11_had_output <https://veniss.net/resource/EX_File/7267595081163302894_1650_ASVe_MiscMappe_dis825.jpg> .
  }
}
```
**Result:** HTTP 200.

### Verification
- New graph contains exactly 3 triples.
- The viewer's `IMAGE_REGION_INFO_QUERY` combined with our `rsp:IIIFConfig` image-id pattern now returns:

| type | carrierImageIRI | imageID |
|---|---|---|
| `image` | `…/EX_File/7267595081163302894_1650_ASVe_MiscMappe_dis825.jpg` | `7267595081163302894_1650_ASVe_MiscMappe_dis825.jpg` |

- [ ] UI check: reopen the source and the visual representation; no crash. _(pending, user)_

### Rollback
```sparql
DROP GRAPH <https://veniss.net/resource/source/c1dee2e6-9679-11ed-bc19-3a5becfe4abd/visual_representation/digitization_process/context>
```
(or the same statement as above with `DELETE DATA`).

## Outstanding (not executed; each needs approval)

### R1 — Remaining 458 Model-A-only images
Same repair, one dedicated graph per image. Review the WHERE clause as a `SELECT` first.
```sparql
INSERT {
  GRAPH ?dpGraph {
    ?img crmdig:L60i_is_documented_by ?dp .
    ?dp a crmdig:D2_Digitization_Process ;
        crmdig:L11_had_output ?file .
  }
} WHERE {
  ?img a rso:EX_Digital_Image ; crm:P1_is_identified_by ?file .
  ?file rso:PX_has_file_name ?name .
  FILTER NOT EXISTS { ?img crmdig:L60i_is_documented_by/crmdig:L11_had_output ?c }
  BIND(IRI(CONCAT(STR(?img), "/digitization_process")) AS ?dp)
  BIND(IRI(CONCAT(STR(?dp), "/context")) AS ?dpGraph)
}
```

### R2 — 7 orphans (no file linked; re-upload required)
- `http://www.researchspace.org/resource/EX_Digital_Image/113010542164380475_groad22.jpg`
- `http://www.researchspace.org/resource/EX_Digital_Image/625383400149937590_Untitled.png`
- `http://www.researchspace.org/resource/EX_Digital_Image/6561415663840981048_groad22.jpg`
- `http://www.researchspace.org/resource/EX_Digital_Image/92b5a137-574b-447a-91b6-4e9d8ddc60d0`
- `http://www.researchspace.org/resource/EX_Digital_Image/b4055bc8-615b-44ba-8d95-40a3c50ac345`
- `https://veniss.net/resource/EX_File/1485360679945064108_0157031.jpg` (an `EX_File` IRI also typed as `EX_Digital_Image`)
- `https://veniss.net/resource/source/257726aa-a4e8-49d2-bacd-927723e40d27/visual_representation`

### Note on `audit/2026-06-15/AUDIT_IMAGE_MODELS.md`
That audit declares `crmdig:` as `http://www.ics.forth.gr/isl/CRMdig/`. The platform and the data
use `http://www.cidoc-crm.org/extensions/crmdig/` (0 triples use the old namespace for
`L60i_is_documented_by`). Its Model B diagnostics (D1, D2, D4) would therefore undercount Model B
and must be re-run with the correct prefix.
