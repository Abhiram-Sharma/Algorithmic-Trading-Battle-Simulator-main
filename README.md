# Algorithmic Trading Battle Simulator

[![Python Version](https://img.shields.io/badge/python-3.7%2B-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> A dynamic simulator that pits multiple algorithmic trading strategies against each other in a real-time battle on historical stock data.

This project simulates a competition between three distinct trading strategies on historical stock data, complete with animated equity curves and a live scoreboard to visualize their performance.

## Table of Contents

- [Strategies](#strategies)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Usage](#usage)
- [File Structure](#file-structure)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## Strategies

1.  **Momentum Strategy (Moving Average Crossover):**
    -   Buys when a short-term moving average crosses above a long-term moving average, sells on the opposite cross.
2.  **Mean Reversion Strategy (RSI-based):**
    -   Buys when RSI indicates oversold, sells when overbought.
3.  **Random Trading Baseline:**
    -   Randomly buys or sells at each step, serving as a baseline for comparison.

## Features

-   **Historical Data**: Downloads historical stock data (default: SPY).
-   **Modular Strategies**: Easily extendable with new trading strategies.
-   **Comprehensive Backtesting**: Performance metrics include cumulative returns, Sharpe ratio, max drawdown, and win rate.
-   **Dynamic Visualization**: Animated equity curve race with a live scoreboard.
-   **Professional UI**: Dark theme, smooth transitions, and a celebration for the winning strategy.

## Tech Stack

-   Python
-   yfinance
-   pandas
-   numpy
-   matplotlib

## Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/AbhiramSharma/Algorithmic-Trading-Battle-Simulator.git
    cd Algorithmic-Trading-Battle-Simulator
    ```

2.  **Install the dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

## Usage

To start the simulation, run the following command in your terminal:

```bash
python main.py
```

## File Structure

-   `main.py`: The entry point for the simulation, handling visualization and animation.
-   `strategies.py`: Contains the implementation of the trading strategies.
-   `backtester.py`: The backtesting engine for evaluating strategy performance.
-   `requirements.txt`: A list of the Python dependencies for the project.
-   `README.md`: This file.

## Contributing

Contributions are welcome! If you have ideas for new strategies or features, feel free to fork the repository and submit a pull request.

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.

*Disclaimer: This project is for educational and demonstration purposes only. It is not financial advice.*

## Contact

Abhiram Sharma - ab23.ar39@gmail.com

Project Link: [https://github.com/AbhiramSharma/Algorithmic-Trading-Battle-Simulator](https://github.com/AbhiramSharma/Algorithmic-Trading-Battle-Simulator)
