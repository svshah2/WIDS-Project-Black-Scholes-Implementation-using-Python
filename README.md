# WIDS-Project-Black-Scholes-Implementation-using-Python
Concepts Learned:

Studied Martingales, Geometrical Brownian motion to model the stock price of a share as the continuous limit of random walks with infinitesmal delay. Used this to simulate a particular stock price for the Black-Scholes Model.

Studied Ito Calculus and basic stochastic differential equations to define a formula for the premium in real time. Used numerical methods (Euler Maryama) to solve this PDE and then find out parameters related to the model.

Studied the Black scholes model in detail, and also the underlying parameters such as the Greeks and implied volatility.

Understood the ramifications of each parameter and how it may affect future predictions, and studied the calculation of the implied volality of an option. Used this knowledge to simulate the volatility skew and interpreted it's implications.

Python Implementation: 

Simulated the Geometrical Brownian Motion and Gaussian White noise process using randomisation.

Initial and modular implementation of parameter calculations using Scipy Stats libraries and the given formula.

Used Numpy and SciPy for math libraries and simulation, and MatPlotLib to display final results.

Requires Numpy, Scipy and Matplotlib libraries to run.

CEV Model:

Used a similar approach for modeling the GBM, with randomisation.

Changed the stochastic differential equation by adding a variable power for the stock price, to look at it's effect on the stock price and greeks/ implied volatility.

Plotted results for 3 values of Gamma: 0.5, 1 , 1.5, with a sanity check performed at Gamma = 1 to make sure it matches the Black Scholes model.

Using the brentq functions, found implied volatility and confirmed the skew/smile in it's curve.

