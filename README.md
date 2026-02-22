# Implied-Volatility-Surface-Modelling-using-SVI



&nbsp; Implied Volatility Surface Modelling using SVI

&nbsp; Overview

This project implements an Implied Volatility (IV) Surface Model using the industry-standard SVI (Stochastic Volatility Inspired) parameterization.

The pipeline:

&nbsp;	Black–Scholes option pricing

&nbsp;	Implied volatility extraction via numerical root-finding

&nbsp;	Total variance transformation

&nbsp;	SVI calibration per maturity

&nbsp;	Construction of a 3D implied volatility surface

The objective is to demonstrate practical volatility surface modelling as performed in derivatives trading and quantitative research environments.

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

&nbsp; Mathematical Framework

&nbsp; Black–Scholes Model

Call price:

C=SN(d\_1)-Ke^(-rT) N(d\_2)



Where:

d\_1=(ln⁡(S/K)+(r+1/2 σ^2)T)/(σ√T)

d\_2=d\_1-σ√T



Market option prices are inverted numerically to obtain:

σ\_impl (K,T)



\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

&nbsp; Total Variance Transformation

Instead of fitting volatility directly, we model total variance:

w(k,T)=σ^2 (K,T)⋅T



Where:

k=ln⁡(K/F)



and Fis the forward price.

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

&nbsp; SVI Parameterization

The SVI model defines total variance as:

w(k)=a+b\[ρ(k-m)+√((k-m)^2+σ^2 ┤ )]



Parameters:

&nbsp;	a → overall variance level

&nbsp;	b → slope of smile wings

&nbsp;	ρ → skewness

&nbsp;	m → horizontal shift

&nbsp;	σ → curvature

Each maturity slice is calibrated independently via nonlinear least squares.

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

⚙️ Project Structure

iv\_surface/

│

├── iv\_surface.py

├── README.md

└── requirements.txt

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

🔍 Key Features

&nbsp;	Black–Scholes pricing engine

&nbsp;	Robust implied volatility solver (Brent method)

&nbsp;	Synthetic volatility smile generation

&nbsp;	Log-moneyness transformation

&nbsp;	SVI calibration with parameter bounds

&nbsp;	3D implied volatility surface visualization

&nbsp;	Modular and extensible architecture

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

&nbsp;  Output

The script produces:

&nbsp;	Calibrated SVI parameters for each maturity

&nbsp;	A 3D implied volatility surface

&nbsp;	Smooth volatility smiles consistent with market microstructure

The resulting surface captures:

&nbsp;	Volatility skew

&nbsp;	Term structure

&nbsp;	Non-linear smile curvature





