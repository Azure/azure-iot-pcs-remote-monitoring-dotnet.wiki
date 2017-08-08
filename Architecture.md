[![Click to open](https://github.com/Azure/azure-iot-pcs-remote-monitoring-dotnet/blob/master/docs/architecture.png)](https://github.com/Azure/azure-iot-pcs-remote-monitoring-dotnet/blob/master/docs/architecture.png)

[Open in draw.io][drawio-url] or use https://github.com/Azure/azure-iot-pcs-remote-monitoring-dotnet/blob/master/docs/architecture.xml with draw.io.

[Public facing services](Public-facing-services)
====================================================
* [Web UI](https://github.com/Azure/azure-iot-pcs-remote-monitoring-webui/wiki)
* [PCS Authentication](https://github.com/Azure/azure-iot-pcs-team/wiki/%5BServices%5D-PCS-Authentication)
* [IoT Hub Manager](https://github.com/Azure/iothub-manager-dotnet/wiki)
* [Device Simulation](https://github.com/Azure/device-simulation-dotnet/wiki)
* [Telemetry data, Rules & Alerts](https://github.com/Azure/device-telemetry-dotnet/wiki)
* [PCS UI Configuration](https://github.com/Azure/pcs-uiconfig-dotnet/wiki)
* [UX Analytics](https://github.com/Azure/azure-iot-pcs-team/wiki/%5BServices%5D-UX-Analytics)

[Internal services](Internal-services)
==========================================
* [Authentication Adapter & Sessions](https://github.com/Azure/azure-iot-pcs-team/wiki/%5BInternal-Services%5D-Authentication-Adapter,-Sessions)
* [Logging system](https://github.com/Azure/azure-iot-pcs-team/wiki/%5BInternal-Services%5D-Logging)
* [D2C Streaming & Simple Triggers](%5BInternal-Services%5D-D2C-real-time-streaming)
* [Machine-Learning-based-Triggers](https://github.com/Azure/azure-iot-pcs-team/wiki/%5BInternal-Services%5D-D2C-real-time-streaming)
* [Storage Adapter](https://github.com/Azure/azure-iot-pcs-team/wiki/%5BInternal-Services%5D-Storage-Adapter)

Azure Resources
================================
* AAD
* Diagnostics repository (ELK, OMS, AppInsight, Elastic Search etc.)
* IoT Hub
* Spark and Azure Stream Analytics (ASA)
* Azure Functions, LogicApps
* PCS data repository (DocumentDB, Cassandra, etc.)


[drawio-url]: https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1#R7Vxbc5s4FP41ntl9SIY7%2BDF2kjY77TSzTqftU0cG2WYLyANyLv31K4HETcKmMQbTxplxzOEmzncun46EJvo8fH4Xg%2B3mI%2FJgMNEU73miX0808pka5B%2BVvDCJMlUzyTr2vUymFIKF%2FxNmQpVLd74HEybLRBihAPvbqtBFUQRdXJGBOEZP1cNWKPAqgi1Yw0ozqGDhggAKh33xPbzJpI5ZOvo99NcbfmdVYXuWwP2xjtEuYveLUASzPSHgl2GHJhvgoaeSSL%2BZ6PMYIZz9Cp%2FnMKB6rWrstmFv3uQYRrjNCbaenfEIgh17bNYw%2FML18LTxMVxsgUu3nwjYE322wWFAtlTyc4UifAtCP6A4P4ANCgGTMkhVh277QTBHAYrTa%2Bqz6xvl1iTyBMfoByztsdIP2eOBZAM9dhPxudijPsIYw%2BeSiD3nO4hCiOMXcgjfaznZKcweLxyDXeOpQJfcP5NtSsgaGjNlwCxqnV%2B8UC35wbQr17Q2Paxp6BEDZJsoxhu0RhEIbgrpzN3Fj7lSUhNLt5QqJPDZx19Lv7%2FRQy6puon64pev7Ix0o9j3H8T4hWEGdhgRUdGIDwhtS4BzaM26AbyHwSPEvgv2gZagXeyyZ2ZawCBeQ3YUs0mqjb3AxjAA2H%2BsuusxGHHw3zA6iJExGEb2G0YtMbIGw8h5w6glRupgwc5Uzx2khCgKX1EmR0QpiWKyW58%2BFTvF40e4AUgS382E7BD1nLA2pkNhrQlQf4FLIvh8J0BeYEh10oL7Naos54IdkLcL27Gq7M10HIG9qZxWl9mbpRyvP1Wxe%2FYN%2B8ycQ%2BDp8%2FTTiv%2BbdTZf6wysVivNdds6li4Jooo5WKoTPOt%2BvphoVkCaNlvG5Nea%2Frra4Q15KBI%2FsI%2BiCbVTC4TUm7JvIllAAhCKEvHksfioMTWrPqopYg9L1WU%2BanaAhNJFPntFCmvrQvu8uXXuqcSUVv5iSPzF7tpd2Kn3yCctyS2CkIxa0J7WgnHWKnZaDeu8HS1DdA9wa%2BcelZX00zoqd2NN3Mv7j76qobwC9Le8nF7W5HYis5%2Fu8rXUYgbL14aQJO7QAxG83y3FxPsRRGAN49HmX5u7x8H82wFH1sVOxul8s8EBtZP07ZtTfysHsEQHcPrJvxe6kIDtGtJZQ7tJwM65xeJKEBtPYM6s8ZiYKzG5AWNuPvLSYBkMjIPos4oRx78CflFM%2BnYmeOepNNvDhxB%2FYcismpqNa%2Fp3hAUMVrIXR1Wu4aNPWiok3IUf7gLWRR5pzpXWpU6Vc8U6%2BwMMYHGZ81dgfkqRofT%2B9Ccbk2V1mWiZsMLMJ1q80WRlGeHQuuivq6vrv4cp6IDAX0dEEMAV7goqrQqVprSEqk46XlXCFpl7z3RjH9uwhxtUUiUFUX24XK8O0iP%2FHZnePmb7ass4AQ1s6HvUE6N1wtqfWIWnI1sKiDzy%2FTmhXfh6DJ6jaOWvR5IlJaV1p8euvSqbc5EpNNmCiKuUszolr5tkx5DLlw8bic4FZmKZfVZTRJOeoyRECZFdL0XqkWna8x9z%2ByZBjdh%2FDMgJNyTCkZSygCB2N2T76ucuhg9gSQDQ5qJrPPghRZG4jQ%2BTEoilq0tuCLF72XTwOAHX%2BRTWQ4DnwqMqk4MTnIOjG%2B0zYikBF%2Bm1nIPVag5mWbpIwMoh5H%2BZJ%2BmSQnTndbjWYJtDg723eKaNfvqNDG19sLlWKmcoJ4SX%2By9D%2BNCI8%2B%2FImF9tGadixURh4KV0wJaS3WQPaVY5SeY5yGBzkm9bn2ErNcvMGvFqbm2ffuqTsqefXS3sKmdgrMMWdmXmO9zEQl1GWgRqmA2xLmR9BhxDEFJKSpT%2BQgJ80thpGDGzvFD1ac2tp7ZILU82e1E9Ibn4Q1KMSf%2F2Z9t27mv2l30kyUKp2yEnJgfGg389kVm1tKQ56oFEVj%2Bj40Smi5R7gVFMXwIUp2t6YIvHM%2FFDCC%2B61mN44WWR86zMj78rw7P7uRT4jbdk0lWFv7ln%2FmrL6C%2BZ6HrthVqdj%2FSfYHKRbfVudUNEjv46G3tKgK%2BPSp0XWBrntdW4gu6opzI9%2FqDySRaKBzBIq%2BjKRxT5hFD40Zo%2B4S4oaufVwnntvY%2BrAMRhY5l9HAREGJ7Sub%2F2MVZiaocJSOAz1y17UZpX%2FBi66Ywj%2FZoYDZWXdbiFsU8aBKn70HUdliQE3BeyGSPC5B7mbGJSxyLXoDeb56tSKJIM4LjQdWX%2BvnRMI52YjQisPqb6tJWOUNIsu4qSw8vQZZQkIDk80h%2BFksi%2F7yKiRBIAJ%2BlgEx08TATgyMPhKiQxTPyf6eBVplsRAhphE2b4k2IqjAujDDSqM0LAgiu2A9P4S8sSLnHehzQYXxhVB9K7AkGd1ri6MxVn0WiGBAWjC1cR5%2BKlg4FpTM5i5m8PgWpZQyLQYv0CabCy%2BgtWJZ1LXv%2FwAHRW0uBluQ5crk4SvKZ1zAxJD1cWujrBTJxneb9bBoTnacoqtdg%2FKYJZRo18yfxHl4HRBRZ5GeMsqgtn1UVo1xltNIHK1DFFVqdUBxtnyNtTf9Fa%2BYDWa%2BaALwmGIbmSi4KARDM03vpdr6MD%2FPXNkmr%2FQcuEdWogMUGPbcxRGIKIbQldm39JMoHlfQenDN3d0wDqBySmpRC2P5P4DeUsu22AgDfqvpMw68h2JKRcOutI6wT9Hsp5%2BcZog2bzSHXLcCqbpD3YCzl5c0ou%2F4mQx%2FTNGzrDMCyXMuAjTMd6RrosheBg0rHXk02dVcXyUZa4ArSWFYiS6pjUwUj46eMiC85X2%2B1dlKStT7fvY9raDdyx4H3K%2BZlHsI4jgFTVlkDmK3MehSRP0r0Sz%2FHEyb3LCeznz%2FXKdquYKomondPThvKzYVxapY%2Bp1qqfU8usHlC9Q0NtWriPqtt1g3em1Us1vEPRPFx%2FzBiM0WJ5TN4x%2FQCWMLgnfVhWrVgijFFYtfqGTmzFBJnJ10oQijK7udXowRuwpXcOn9d0FeJLQItZ2fd34FKMv2c1E0SfchbQVs3y5XnrNzlk4tQiGk38BC%2Fc8fnnOf6SjrZhX5pixDO7CHhtVgg8C7x3SVoUGRe6hOjrVXgts1d47R4XgOxxTY69r2i2yyyS2kdvQ5tazSg0u92gurj4lll%2FZcysXanDF%2FAcsUNRWlfnPAuimpEbhOC1EhvZw0trYdrRJcveyco3PL%2F%2FghuTzWJ1%2BAypYvl9%2FeZ%2F