```
C4 bolivia integration
└─ RUN_DEF                deforestation-secondary-vegetation       temporal rules
   └─ RUN_DEF_FT          deforestation-secondary-vegetation-ft    spatial filter (5 px, year by year)
      ├─ RUN_DEF_ANNUAL         …-annual                           transition*100 + coverage(year-1)
      │  └─ RUN_DEF_ACCUMULATED …-accumulated                      first event per period
      ├─ RUN_DEF_FREQUENCY      deforestation-frequency            number of years with deforestation
      └─ RUN_SV_AGE             secondary-vegetation-age           consecutive years in secondary veg.
```
