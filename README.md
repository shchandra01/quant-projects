# quant-projects

A Python library for quantitative finance calculations, including Brownian motion simulations and option pricing models.

## Features

- **Brownian Motion Simulation**:
  - 1D Geometric and Arithmetic Brownian motion
  - N-dimensional correlated Brownian motion with Cholesky decomposition
  - Vasicek interest rate model

- **Option Pricing Models**:
  - European options (call/put)
  - Asian options (arithmetic average)
  - Geometric Asian options
  - Lookback options
  - Basket options (multi-asset)

## Requirements

- Python 3.11+
- numpy >= 2.4.0
- scipy >= 1.17.0

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/quant-projects.git
cd quant-projects
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. For development (with testing tools):
```bash
pip install -r requirements-dev.txt
```

## Usage

```python
import numpy as np
from src.brownian_1d import geometric
from src import pricers

# Set parameters
initial = 100
paths = 10000
mu = 0.01
sigma = 0.1
timesteps = np.arange(0, 1, 0.01)
strike = 100

# Price a European call option
call_price = pricers.european(initial, timesteps, paths, mu, sigma, strike, flavor='call')
print(f"European call price: {call_price}")

# Price an Asian option
asian_price = pricers.asian(initial, timesteps, paths, mu, sigma, strike)
print(f"Asian call price: {asian_price}")
```

## Project Structure

```
quant-projects/
├── src/
│   ├── brownian_1d.py    # 1D Brownian motion models
│   ├── brownian_nd.py    # N-dimensional Brownian motion
│   └── pricers.py        # Option pricing functions
├── tests/
│   ├── brownian_tests.py
│   ├── brownian_tests_nd.py
│   └── test_nd.py
├── requirements.txt      # Production dependencies
├── requirements-dev.txt  # Development dependencies
└── README.md
```

## Security

For a detailed dependency audit and security analysis, see [DEPENDENCY_AUDIT.md](DEPENDENCY_AUDIT.md).

## License

See [LICENSE](LICENSE) file for details.