# DbfFieldReceipt

[配布ZIPをダウンロード](./DbfFieldReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline **DBF field-name binding audit and explicit alias plan** for schema exports. A 10-character DBF naming limit and order-dependent collision handling can silently change which column a report or importer reads by name. Reordering or retiring fields can leave old names in place while their logical owners change.

DbfFieldReceipt compares two ordered field manifests using the actual installed GDAL Shapefile/DBF driver. It checks physical DBF field descriptors and a synthetic marker per stable ID, and evaluates old-name lookups after reopening the new DBF. It proposes explicitly assigned aliases preserving retained column names and reserving retired names.

## Quick start

Python 3.10+ and installed official GDAL native shared library with the built-in ESRI Shapefile driver (tested Linux libgdal.so.36 / GDAL 3.10.3). The app uses standard-library ctypes; Python GDAL bindings are not required. No network or paid service.

~~~sh
python dbf_field_receipt.py examples/reorder/manifest.json > receipt.json
~~~

Optional explicit alias mapping, to a **new** JSON file:

~~~sh
python dbf_field_receipt.py examples/retired-reuse/manifest.json \
  --plan-output aliases.json > receipt.json
~~~

Manifest version 1 contains before/after ordered lists with id and name. Duplicate requested names are accepted; IDs must be unique in each list. The user explicitly assigns stable IDs; no identity inference from data.

~~~json
{
  "version": 1,
  "before": [
    {"id":"stock","name":"abcdefghijStock"},
    {"id":"count","name":"abcdefghijCount"}
  ],
  "after": [
    {"id":"count","name":"abcdefghijCount"},
    {"id":"stock","name":"abcdefghijStock"}
  ]
}
~~~

Both automatic exports have names abcdefghij and abcdefgh_1 but their owners reverse. Old-name lookup uses actual distinct synthetic markers.

Exit 0: scoped automatic naming/old-name lookup unchanged and plan ready (not absence of truncation or full data equivalence). 2: findings including an incomplete automatic schema; plan may still be ready. 3: requested explicit plan withheld. 1: malformed/unsupported manifest, native or I/O error; stderr only. Argument errors may return 2 without a report. Manifest unchanged; existing output refused.

## Evidence

Each snapshot is a disposable nonspatial DBF of width-20 string fields and a single artificial record. Unique stable marker per ID is derived from the union of supplied IDs, not column content. The receipt records requested/emitted names, order, native diagnostics, raw physical field names/widths, actual record marker, header/record length and witness SHA-256. The app reopens the DBF with OGR, checks the recorded physical evidence, and actually queries old names with OGR_F_GetFieldIndex and reads their marker. Physical case-insensitive name map and native lookup must agree.

Old alias status: same_id (candidate lookup returns prior ID even if casing changes), missing (no field), retargeted (different ID). ID findings distinguish added/retired, source name/order/physical alias changes, and alias case-only changes. Order change alone does not imply wrong lookup. Automatic creation failure reports the verified prefix only and withholds the whole automatic comparison.

## Explicit alias plan

Retained stable IDs keep the old emitted physical name exactly even when source name changes. Reserve all old aliases case-insensitively, including retired IDs, to avoid reuse by new fields. For new IDs in sorted ID order (independent of candidate field order), try natural first ten characters, then the first free source prefix up to six characters plus underscore and 3-digit serial 001..999. This explicit policy differs from GDAL automatic laundering. Output uses candidate field order.

After assignment, the entire explicit candidate is created with native exact mode (approx_ok=0), physical/reopened names and markers checked, each retained old alias must read the same ID and each retired alias be absent. No partial plan is exported. If the old automatic schema failed, its binding is unknown and plan withheld. If only the candidate automatic schema exhausted its naming family, the explicit plan can still succeed. Output JSON contains source manifest hash, field id/source_name/alias/allocation source and retired reserved aliases. It is a schema mapping/preflight, not conversion of actual DBF records or shapefiles.

## Scope and limitations

One JSON <=256 KiB; 1..128 fields per side. Stable ID ASCII letters/digits/._- (max 80), requested field names ASCII identifier style starting with letter/underscore followed by letters/digits/underscore (max 64). Physical aliases max 10. Witness uses synthetic strings only, fixed artificial DBF date, CP1252 for ASCII, no geometry. Installed GDAL C library, plugin discovery disabled; built-in Shapefile driver required. Input only the supplied manifest; all DBF operations create/read disposable witnesses. Temporary files removed after execution.

Not supported: actual DBF data/values, numeric/date precision, field type/domain changes, SQL pseudo-fields, joins, actual geometry, actual file conversion, non-ASCII field names, .shp.xml sidecar aliases, other DBF dialects, reserved-name rules in other readers or newer GDAL logical long-name alias features. Native version recorded. If logical reopen names differ from physical descriptor names, refuse. Only observed OGR lookup route is verified. Other OS/version/apps and demand unverified.

## Concrete differentiation and primary references

GDAL Shapefile driver describes physical DBF ten-character names and collision serials. Tested 3.10.3 uses suffix underscore then 1..9, then two digits 10..99 without the underscore after the first eight characters; even short names exhibit this behavior. The 101st collision in one naming family can fail. This was observed on the actual writer; other versions may differ (driver documentation also describes .shp.xml logical names/aliases from 3.13). Existing GDAL creation and ogrinfo provide schema/values of individual outputs. This adds before/after stable-ID lookup evidence, retired-name reservation and verified explicit alias assignment. Existing portfolio LabelBindingReceipt explored SQL result labels, NameQuay ZIP filename coding, WmsPixelReceipt WMS geometry, PackedMeasureReceipt classic netCDF packing. This is a different DBF field-name creation workflow. Portfolio keyword search for DBF/Shapefile/field name returned no exact match, not proof of global novelty or demand.

Primary sources:
- [GDAL Shapefile / DBF driver](https://gdal.org/en/stable/drivers/vector/shapefile.html)
- [GDAL v3.10.3 OGR Shapefile layer source](https://github.com/OSGeo/gdal/blob/v3.10.3/ogr/ogrsf_frmts/shape/ogrshapelayer.cpp)
- [GDAL v3.10.3 DBF implementation](https://github.com/OSGeo/gdal/blob/v3.10.3/ogr/ogrsf_frmts/shape/dbfopen.c)
- [GDAL Vector C API](https://gdal.org/en/stable/api/vector_c_api.html)
- [ogrinfo](https://gdal.org/en/stable/programs/ogrinfo.html)

## Synthetic examples and verification

12 synthetic CLI examples: reorder, retired-reuse, case-duplicate, short-digit, long-digit, preexisting-suffix, after-exhaustion, before-exhaustion, unchanged, natural-new, source-rename, case-only. Each has actual CLI receipt and alias JSON if ready.

~~~sh
python -B tests/fixtures.py
python -B tests/oracle.py
python -B tests/boundaries.py
python -B tests/guards.py
# Optional installed system Python GDAL bindings and ogrinfo:
python -B tests/native_ogr.py
~~~

Independent ASCII naming oracle enumerates physical candidate and suffix sequence; independent explicit allocation oracle. Across 182 pairs, 9,033 automatic fields and 4,380 explicit fields checked against native and DBF physical markers. 2,067 old alias lookups retargeted, including 312 retired aliases reused. Ready explicit plans preserved all 3,869 retained old lookup bindings and reserved 585 retired aliases. One candidate auto-exhaustion rescued; one old auto-exhaustion withheld. Additional 399 short sequences, 14 capacity schemas, 24 candidate order permutations. Separate Python OGR writer/reopen verified 155 artificial DBFs with independent raw descriptors/record values; actual ogrinfo -ro -al -json -features checked 260 field names/marker values in 11 synthetic witnesses. All fixtures artificial; tests never open user DBF files. Reports in verification/ for Python 3.12.16 and 3.13.5 with same GDAL 3.10.3, plus system Python bindings/ogrinfo. Other GDAL versions, OS, real datasets, field types and demand unverified.

MIT license.
