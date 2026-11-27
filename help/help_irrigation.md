# Irrigation module

The irrigation module makes use of the land use map to indicate which crops are irrigated and which are not. The irrigation table includes the start of the irrigation season (Start date) and the end of the irrigation season (End date). Both dates should be provided as the day of the year, between 1 (1 January) and 366 (31 December, accounting for leap years). In the last column the management allowed depletion (MAD; -) should be indicated. The management allowed depletion is a crop-specific model parameter with a tipping point at MAD = 1. Values of MAD below 1 indicate that no plant water stress is allowed and above 1 some plant water stress is allowed. The irrigation is applied according to the MAD. The tables should contain a line for each land use ID. The start date, end date and MAD should be set to 0 for the land use classes without irrigation.

**Table 1: Irrigation table**

| ID | Start date | End date | MAD |
| :--- | :--- | :--- | :--- |
| -99 | 1 | 2 | 3 |
| 1 | value1 | value2 | value3 |
| etc | etc | etc | etc |
