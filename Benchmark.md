Data points and test points are uniformly distributed over a unit sphere.

Ordinary kriging with exponential model with psill = 1.0, range = 0.02, nugget = 0.0.

Polatory fitted within the absolute accuracy 1e-4 at all data point.

Time is measured for a single run. Time shown below are in seconds.

<table>
  <tr>
    <th>Data points</th>
    <th>Test points</th>
    <th>Polatory (wall-clock)</th>
    <th>Polatory (CPU)</th>
    <th>R/gstat (wall-clock)</th>
  </tr>
  <tr>
    <th rowspan="4">1k</th>
    <th>1k</th>
    <td>4</td>
    <td>11</td>
    <td>2</td>
  </tr>
  <tr>
    <th>10k</th>
    <td>4</td>
    <td>11</td>
    <td>10</td>
  </tr>
  <tr>
    <th>100k</th>
    <td>4</td>
    <td>12</td>
    <td>89</td>
  </tr>
  <tr>
    <th>1M</th>
    <td>7</td>
    <td>18</td>
    <td>883</td>
  </tr>
  <tr>
    <th rowspan="4">10k</th>
    <th>1k</th>
    <td>23</td>
    <td>149</td>
    <td>326</td>
  </tr>
  <tr>
    <th>10k</th>
    <td>23</td>
    <td>158</td>
    <td>N/A<sup>1</sup></td>
  </tr>
  <tr>
    <th>100k</th>
    <td>24</td>
    <td>160</td>
    <td>N/A<sup>1</sup></td>
  </tr>
  <tr>
    <th>1M</th>
    <td>27</td>
    <td>168</td>
    <td>N/A<sup>1</sup></td>
  </tr>
  <tr>
    <th rowspan="4">100k</th>
    <th>1k</th>
    <td>69</td>
    <td>499</td>
    <td>N/A<sup>2</sup></td>
  </tr>
  <tr>
    <th>10k</th>
    <td>71</td>
    <td>517</td>
    <td>N/A<sup>2</sup></td>
  </tr>
  <tr>
    <th>100k</th>
    <td>75</td>
    <td>542</td>
    <td>N/A<sup>2</sup></td>
  </tr>
  <tr>
    <th>1M</th>
    <td>78</td>
    <td>552</td>
    <td>N/A<sup>2</sup></td>
  </tr>
  <tr>
    <th rowspan="4">1M</th>
    <th>1k</th>
    <td>350</td>
    <td>2531</td>
    <td>N/A<sup>2</sup></td>
  </tr>
  <tr>
    <th>10k</th>
    <td>385</td>
    <td>2782</td>
    <td>N/A<sup>2</sup></td>
  </tr>
  <tr>
    <th>100k</th>
    <td>385</td>
    <td></td>
    <td>N/A<sup>2</sup></td>
  </tr>
  <tr>
    <th>1M</th>
    <td></td>
    <td></td>
    <td>N/A<sup>2</sup></td>
  </tr>
<table>

1. The computation did not complete within 30 minutes.
1. The computation did not run because of the lack of the memory.
