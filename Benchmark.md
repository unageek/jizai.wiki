Data points and test points are uniformly distributed over a unit sphere.

Exponential covariance model with psill = 1.0, range = 0.02, nugget = 0.0.

Polatory fitted within the absolute accuracy 1e-4.

Time is measured for a single run. Time shown below are wall-clock time in seconds, which includes I/O and possibly other interruptions.

<table>
  <tr>
    <th>Data points</th>
    <th>Test points</th>
    <th>Polatory</th>
    <th>R/gstat</th>
  </tr>
  <tr>
    <th rowspan="4">1k</th>
    <th>1k</th>
    <td>4</td>
    <td>2</td>
  </tr>
  <tr>
    <th>10k</th>
    <td>4</td>
    <td>10</td>
  </tr>
  <tr>
    <th>100k</th>
    <td>4</td>
    <td>89</td>
  </tr>
  <tr>
    <th>1M</th>
    <td>7</td>
    <td>883</td>
  </tr>
  <tr>
    <th rowspan="4">10k</th>
    <th>1k</th>
    <td>23</td>
    <td>326</td>
  </tr>
  <tr>
    <th>10k</th>
    <td>23</td>
    <td>N/A<sup>1</sup></td>
  </tr>
  <tr>
    <th>100k</th>
    <td>24</td>
    <td>N/A<sup>1</sup></td>
  </tr>
  <tr>
    <th>1M</th>
    <td>27</td>
    <td>N/A<sup>1</sup></td>
  </tr>
  <tr>
    <th rowspan="4">100k</th>
    <th>1k</th>
    <td>69</td>
    <td>N/A<sup>2</sup></td>
  </tr>
  <tr>
    <th>10k</th>
    <td>71</td>
    <td>N/A<sup>2</sup></td>
  </tr>
  <tr>
    <th>100k</th>
    <td>75</td>
    <td>N/A<sup>2</sup></td>
  </tr>
  <tr>
    <th>1M</th>
    <td>78</td>
    <td>N/A<sup>2</sup></td>
  </tr>
  <tr>
    <th rowspan="4">1M</th>
    <th>1k</th>
    <td></td>
    <td>N/A<sup>2</sup></td>
  </tr>
  <tr>
    <th>10k</th>
    <td></td>
    <td>N/A<sup>2</sup></td>
  </tr>
  <tr>
    <th>100k</th>
    <td></td>
    <td>N/A<sup>2</sup></td>
  </tr>
  <tr>
    <th>1M</th>
    <td></td>
    <td>N/A<sup>2</sup></td>
  </tr>
<table>

1. The computation did not complete within 30 minutes.
1. The computation did not run because of the lack of the memory.
