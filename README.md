# MapBiomas Bolivia - Vegetation loss and Secondary vegetation
This repository contains the script for annual mapping of primary vegetation loss and secondary vegetation, derived from the land use and land cover maps by temporal rules applied pixel by pixel. It follows the approach and pipeline of the [**MapBiomas Brazil deforestation and secondary vegetation repository**](https://github.com/mapbiomas/brazil-deforestation-sec-vegetation).
The general methodology is described in [**MapBiomas Bolivia Algorithm Theoretical Basis Documents (ATBD)**](https://bolivia.mapbiomas.org/downloads/documentos-descriptivos-del-metodo-atbd/)

Products and processing chain:

```
C4 bolivia integration
└─ RUN_DEF                deforestation-secondary-vegetation       temporal rules
   └─ RUN_DEF_FT          deforestation-secondary-vegetation-ft    spatial filter (5 px, year by year)
      ├─ RUN_DEF_ANNUAL         …-annual                           transition*100 + coverage(year-1)
      │  └─ RUN_DEF_ACCUMULATED …-accumulated                      first event per period
      ├─ RUN_DEF_FREQUENCY      deforestation-frequency            number of years with deforestation
      └─ RUN_SV_AGE             secondary-vegetation-age           consecutive years in secondary veg.
```

## Public data
projects/mapbiomas-bolivia/assets/LAND-COVER/COLLECTION-4/INTEGRATION/bolivia_collection4_loss_secondary_vegetation_v1

## Contact
MapBiomas Bolivia | mapbiomas.bolivia@gmail.com
