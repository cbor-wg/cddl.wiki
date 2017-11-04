This wiki page could be used to collect isolated examples for CDDL matching.

E.g.,

``` CDDL
a = { 5: int //
      (5: text,
       6: bytes)
    }
```

matches:
``` CBOR-diag
{5: "alligator", 6: h'54657472616E7963687573'}
{5: "unrepartable", 6: h'6865726F6E6572'}
{5: 3613}
{5: "epigrammatize", 6: h'666C75696469736D'}
{5: 4652}
{5: -371}
{5: "Melica", 6: h'7570636F636B'}
{5: "tukra", 6: h'756E636F6E7369676E6564'}
{5: "behorn", 6: h'61646D696E6963756C617279'}
{5: "professionalist", 6: h'416C62'}
```