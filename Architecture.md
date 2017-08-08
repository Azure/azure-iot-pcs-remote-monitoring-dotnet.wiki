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


[drawio-url]: https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1#R7Vxbc6M2FP41nmkfkgHEzY%2B2k3TT2Z3N1Om0fdqRQbZpAXlAzmV%2FfSUQVwmbxBjMbpwZxxxu4nzn8ulIaAIWwctvEdxtv2AX%2BRNNcV8m4GaiaZqhA%2FqPSV65RJvaqWQTeW4qUwrB0vuOUqGaSfeei2IuS0UEY594u6rQwWGIHFKRwSjCz9XD1th3K4Id3KBKM5hg6UAfCYf95blkm0pto3T0J%2BRtttmdVYXvWUHnv02E9yG%2FX4hDlO4JYHYZfmi8hS5%2BLonA7QQsIoxJ%2Bit4WSCf6bWqsbuGvXmTIxSSNidYHKQn6O%2F5Y%2FOGkddMD89bj6DlDjps%2B5mCPQHzLQl8uqXSn2sckjsYeD7D%2BRFucQC5lEOq2mzb8%2F0F9nGUXBPMZzd3dwaVxyTC%2F6HSHjP50D0ujLfI5TcRn4s%2F6hOKCHopifhz%2FoZwgEj0Sg%2FJ9prc%2FLg9Xtk6v8ZzgS69fyrblpDVNZ1bFbeoTX7xQrX0B9euXNPa9LimkUsNkG%2FiiGzxBofQvy2kc2cfPeVKSUws2VKqkKAXj%2Fxd%2Bv0PO%2BSaqZuqL3r9m5%2BRbBT7%2FkWEvHLM4J5gKioa8RnjXQnwDFqjbgCfkP%2BEiOfAQ6DFeB85%2FJm5FgiMNogfxW2SaeMgsBHyIfGequ56CkYZ%2BB8YHcVIHwwj6wOjlhiZg2Fkf2DUEiN1sGBnqJcOUkwVRWaMyVFRQqK47M5jT8VPcbMjHB%2FGseekQn6IeklY69OhsNYEqP9CKyr4816AvMCQ6aQF92tUWc4FOyBvV5ZtVtmbYU8F9qZmtLrM3kzldP2pitWzb1gX5hwCT18kn1b836iz%2BVpnYL1ea47T1rGAJIgqxmCpTvCsh8Vyopk%2Bbdp8FdFfG%2FZrtidb%2BlA0fhAPhxNmpyYMmDel31SyRBQgHMbiyWPxUX1qVH1UnUp8FMh81OgACaWLfPaOFNbWhQ55c%2BvcU4kprfxFl%2FiL1bW78FMfsEdbklsEJRm1oD2tBeO0Vfy0GtZ5O1qG6B7g1i49KivJp3VU7saaFHWo6KvqyjtA%2F8jLyWWNzE5k9tNdvpZazGD5WheSxD1%2BpIJP%2B5WYeL%2FAEG5QNNr8a4G2%2BbcDjgzETsb5fLPBAbWz9O2bU38rBzBFB7D7yb9XQEjAVg3ptKHdJGD70mJxJYiNJzCn1nhKzJWY3IAxNx95abAMDsZR9HnFKMO%2FAn5RTPrnQvDOU2m6JxtCfMOQWTU16zfs7wQLGKxkL46q3KAnj7ZUSLhLL9j7vIs80pybd3H6yLlinf0R%2Bai4zOUrMD%2BlyFCgP%2F3JxmR5XSZcxbww85UVbzRZWUY4tC76ZTa7%2BXWYgg70vU1IBT5ak66g0qpQaUpLqOqk410lbJG590w3DrENa7hBJVVSEAXD5Xp1kB75j8j0DjHbd1vGGWhgQ9%2BjnhjNM9b%2BxCo8G9lSYOjS7z9j1oWvx%2BAFDtfeZiRZUqQZmt0jzVBlcy5ShcY7GGYqzVidktdN0mPo5cuHjUTnAjMxjR5VDkSTXuA4wDGV3axE6pFq2vWecvumQY3afwTpCbc0wtGUskQwcrZ0e%2FZ9H6FHuKIAaAvRNR69gKFI3cZDcQnE0tUlN0TEuW46eJyAg6neDvBceFJlcnCCc3R0o31GLCXgIr2Wc7BazcE8SxcJWDmG%2FJt5EpAUojuvw7UG2xga7IPFM230029kaIPB5lqpGUM5I7yZ%2F3KEj404%2F4iM%2Bd2WcS5WTBUGX0sH7BjZjQ%2BQZjUjyVkO0vmc5LvWZ1hKzTLTRrybW1vnn%2FqkHOhnVwu7ygUY67CFXZn5DjexEMhIi0AN0yHWpazPQCIEA0ZJqdJfaYCPGzsNI2aWV2o2EJu79dQSqeXZZi%2BqZyQXP0mKMdjf4Wzbzn2N%2FrKPJFkodTvMiMmR8eC3JzKzlpY0Wz2SyOpndJzIgEi5lwRH7CVAcbqmC3dkPBM%2FhPACtB7DS1YWuczK%2FPi7Mll2v5QCv%2F6RTLqq8Df3zN9tGf0lEwBqL9SCbKT%2FDJOLLLN3qxsicvTX2ThQAnx%2FVOq8wNI4r63GFYCtnsv0sgeVT7JQXEhgUkVXvuDQo4TCCzfsCfd%2BUTuvFs5r733MfBgFjWX2cRAQYXgKWLZIQM41VmJoxwmI73HXLXtRkle8CDnJjCNwQ42Gycs63KHIow1CzH3Yug4rGgIeCtmcE2F6D2M%2BMZhj0Wuwmy3yVSkUSQawHeQ4Mn9f2YaeTMzGFFaPMH1aSkcoaaZVRcnOytBllCQg2VmkPwklkX%2Ffh1SJNABOksEmNngYC8DRhyNVSCIUe9%2BTwatUtyIELMLG3PAnxVQYB4UpaExnlID5M76DsPjLyhIOdd7HJBhf6VUHAgd7eG%2Fh6tMaV7en4iwaTZegoHfhKuJcvGQwMInJacz84SFQTXNIBFqsXyANVmZ%2Fwaqm81rwciGy19LgZTo2Wq3PErymdcx0SQ9XFro6wUycZ%2FmwX%2FmU52nKOrHYnymCmXqNfMn8B8jA6AKLvIxxEdWFi%2BoitOuMNppAZeqYIqtTqoONM%2BTtqb9orXzGmw13wNeYoIBeycG%2BT6MZHm%2F9rtfRgez1zZJqf8ermHdqEDVBl28scBDAkG8JXZs%2FaDJB5X1HpwzdP7AA6vk0piUQtj%2BT%2Bg3jLPudj6E76r6TMOvIsiWkXDrrSOsE%2FR7KefnGaINm80h1y3Aqm6Q92As5eXNKLv%2BVksfkzRs2wzAolzLQE0rGeka6LIXgYNKx17NNnVXF8lGauHy8kRWI4uqY1NFI%2BPXLMg3Os93uPoyT1ifbDxFr7RbtefA%2B5%2FzME1jHCUCqaksg85U5T0IyS9K9Es%2FxxMmDywkc5s%2F1ynarmCqJqJ3T04bys65fm6WPodaqn1PTqB5QvUNDbVq4jwqsusFni14deYeiebj%2BlDEYvcXymFnH9DNcIf%2BB9mF5tWKFCcFB1eobOrEVE%2BQmXytBKMr89k5jB2%2Fhjt05eNmwVYivIStmpd%2FfoMMw%2FpbWTDB7yrnPWjXPl%2Bet3%2BSYiTOLaDTxM7xwl80%2FL9ZTEjvaunVtiBHP6CLgtVkh8CLw3sdJUWRc6FKiD6rwmkav8Fo9LgDZ45ocB1%2FRbJdZJLWP3oY2tZpRaFa7QXVx8S2j%2FsqYUbtShy%2Fg2WKHorSuzmUWRDU9NwjBayU2coCX1sK0DVSRl8rKN1l%2Bf4Mb081idfgUqWL5fXD7Pw%3D%3D