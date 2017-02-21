
| Binary | Static | Optimization | Size
|--------|--------|--------------|-----
| Yosys  | No     | -Os          | 6 Mb
| Yosys  | Yes*   | -Os*         | 7.5 Mb
| ABC    | No     | -O           | 14 Mb
| ABC    | No     | -O2          | 14 Mb
| ABC    | No     | -Os          | 9.3 Mb
| ABC    | Yes*   | -O*          | 15 Mb
| ABC    | Yes    | -O2          | 15 Mb
| ABC    | Yes    | -Os          | 11 Mb

*default configuration

Note: build yosys without "-ggdb" and yosys-abc without "-g"