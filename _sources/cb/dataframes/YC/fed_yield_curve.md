# Dataframe: `YC:fed_yield_curve` - Federal Reserve Yield Curve Parameters

Daily Nelson-Siegel-Svensson yield curve parameters (BETA0-BETA3, TAU1, TAU2) estimated by Gurkaynak, Sack, and Wright, published by the Federal Reserve Board.


## DataFrame Glimpse

```
Rows: 16978
Columns: 31
$ SVENY01          <f64> 4.099
$ SVENY02          <f64> 4.133
$ SVENY03          <f64> 4.1786
$ SVENY04          <f64> 4.233
$ SVENY05          <f64> 4.2941
$ SVENY06          <f64> 4.3597
$ SVENY07          <f64> 4.4282
$ SVENY08          <f64> 4.4981
$ SVENY09          <f64> 4.5682
$ SVENY10          <f64> 4.6373
$ SVENY11          <f64> 4.7047
$ SVENY12          <f64> 4.7697
$ SVENY13          <f64> 4.8315
$ SVENY14          <f64> 4.8899
$ SVENY15          <f64> 4.9444
$ SVENY16          <f64> 4.9947
$ SVENY17          <f64> 5.0406
$ SVENY18          <f64> 5.0821
$ SVENY19          <f64> 5.119
$ SVENY20          <f64> 5.1514
$ SVENY21          <f64> 5.1792
$ SVENY22          <f64> 5.2025
$ SVENY23          <f64> 5.2214
$ SVENY24          <f64> 5.2359
$ SVENY25          <f64> 5.2463
$ SVENY26          <f64> 5.2527
$ SVENY27          <f64> 5.2552
$ SVENY28          <f64> 5.2539
$ SVENY29          <f64> 5.2491
$ SVENY30          <f64> 5.241
$ Date    <datetime[ns]> 2026-07-10 00:00:00


```

## Dataframe Manifest

| Dataframe Name                 | Federal Reserve Yield Curve Parameters                                                   |
|--------------------------------|--------------------------------------------------------------------------------------|
| Dataframe ID                   | [fed_yield_curve](../dataframes/YC/fed_yield_curve.md)                                       |
| Data Sources                   | Federal Reserve                                        |
| Data Providers                 | Federal Reserve Board                                      |
| Links to Providers             | https://www.federalreserve.gov/data/nominal-yield-curve.htm                             |
| Topic Tags                     | Treasury, Yield Curve, Federal Reserve                                          |
| Type of Data Access            |                                   |
| How is data pulled?            | Web download via Python                                                    |
| Data available up to (min)     | None                                                             |
| Data available up to (max)     | None                                                             |
| Dataframe Path                 | /Users/d22doman/Desktop/hw3-david-domanski/_data/fed_yield_curve.parquet                                                   |


**Linked Charts:**

- None


## Pipeline Manifest

| Pipeline Name                   | Treasury Securities and the Yield Curve                       |
|---------------------------------|--------------------------------------------------------|
| Pipeline ID                     | [YC](../../../index.md)              |
| Lead Pipeline Developer         | Jeremiah Bejarano             |
| Contributors                    | Jeremiah Bejarano           |
| Git Repo URL                    |                         |
| Pipeline Web Page               | <a href="file:///Users/d22doman/Desktop/hw3-david-domanski/docs/index.html">Pipeline Web Page      |
| Date of Last Code Update        | 2026-07-18 18:27:33           |
| OS Compatibility                |  |
| Linked Dataframes               |  [YC:crsp_treasury_consolidated](../../dataframes/YC/crsp_treasury_consolidated.md)<br>  [YC:fed_yield_curve](../../dataframes/YC/fed_yield_curve.md)<br>  |


