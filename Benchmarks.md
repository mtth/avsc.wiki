# Benchmarks

Displayed rates were computed over 100,000 records, taking the median of 10
runs. Percentages are relative to the fastest throughput for the schema. `-1`
values indicate that the library doesn't support the schema.

All benchmarks were run on a MacBook Air (1.7GHz processor). The code is
available in the `benchmarks` folder of the main `avsc` repository.


## Decoding

```
library          java-avro      node-avro-io     node-avsc      node-json     node-pson     python-fastavro
                       ops    %          ops   %       ops    %       ops   %       ops   %             ops   %
schema
ArrayString.avsc   1543577  100       196901  13   1080074   70   1092644  71    439647  28          145100   9
Bytes.avsc         3968316  100       404416  10   1483483   37    711328  18    861687  22          574610  14
Cake.avsc           463217  100           -1  -1    134952   29    107116  23     48064  10           25052   5
Coupon.avsc        1368931  100        66665   5    340938   25    320089  23    115876   8           61201   4
Double.avsc        5406037  100       365192   7   4738529   88   1627301  30    826621  15          670045  12
Enum.avsc          3906310   63       474482   8   6206217  100   2153439  35    753914  12          556355   9
Human.avsc         1523237  100        91015   6    593982   39    380637  25    185770  12          113008   7
Int.avsc           4494586  100       460247  10   4300730   96   2299834  51    942634  21          541111  12
Long.avsc          4524980  100       463316  10   2400202   53   2222159  49    974210  22          384775   9
Person.avsc        2283153  100           -1  -1   2147519   94    867258  38    338275  15          217941  10
String.avsc        3816849  100       341367   9   3453394   90   1861753  49    755466  20          483208  13
User.avsc           620540  100           -1  -1    123538   20    111006  18     54392   9           19665   3
```

## Encoding

```
library          java-avro      node-avro-io    node-avsc      node-json      node-pson    python-fastavro
                       ops    %          ops  %       ops    %       ops    %       ops  %             ops   %
schema
ArrayString.avsc    799680   78        19794  2    378773   37   1019684  100     72356  7          127923  13
Bytes.avsc         1306363   98        88704  7   1334051  100    203667   15     80323  6          527628  40
Cake.avsc           183818  100           -1 -1    122523   67     58780   32      7343  4           15469   8
Coupon.avsc         732549  100         7061  1    412467   56    141425   19     34735  5           46028   6
Double.avsc        1392977   86           -1 -1   1624890  100   1594541   98     92311  6          622198  38
Enum.avsc               -1   -1        63045  3   1473681   66   2231908  100     91249  4          453060  20
Human.avsc          888100  100        15332  2    526821   59    175914   20     33199  4           89201  10
Int.avsc           1371765   60        72794  3   1856386   81   2299714  100     95166  4          474029  21
Long.avsc          1409461   80        43062  2   1754079  100   1690036   96     92328  5          314160  18
Person.avsc         972303   87           -1 -1   1123535  100    991154   88     36177  3          160870  14
String.avsc        1273918   66        80141  4    901103   47   1930707  100     90046  5          392993  20
User.avsc           266066   73           -1 -1    362800  100     77306   21      6508  2           15299   4
```
