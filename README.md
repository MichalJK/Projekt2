Aplikacja została napisana w Quarto Shiny Dashboard w Pythonie i jest dostępna pod adresem: [Losowanie 2D / 2D Random sampling ](https://michal-kolodziejczyk.shinyapps.io/projekt2/)

 

# Temat: Losowanie 2D 

 

Celem aplikacji jest zobrazowanie różnic pomiędzy losowaniami typu 'Monte Carlo' i 'LHS' (Latin Hypercube Sampling) dla dwu zmiennych rzeczywistych oraz zaznajomienie z zastosowanymi rozkładami prawdopodobieństwa zmiennych ciągłych: 

Gauss, 

Gamma,  

Log-Normal, 

Weibull,     

Beta, 

Uniform.    

 

 

Wybór rozkładów podyktowany był faktem, że rozkład normalny Gaussa zawiera wartości od minus do plus nieskończoności. Rozkłady Gamma, Log-Normal, Weibulla i Beta pokrywają wyłącznie wartości dodatnie, więc są lepiej dostosowane do modelowania rozkładu wielkości fizycznych, zwłaszcza, gdy są one nieco tylko większe od zera. Ich rozrzut ma często rozkład niesymetryczny, prawoskośny. 

 

Aplikację utworzono w VS Code w Quarto. Zastosowane biblioteki Pythona: 

shiny, 

shinywidgets, 

plotly, 

pandas, 

numpy , 

scipy, 

python-i18n. 

 

 

 

 

 

&nbsp; 

 

-------------------------------------------------------------------------------------------------------------------------------------- 

 

 

 

 

 

The application was developed using Quarto Shiny Dashboard in Python and is available at: [Losowanie 2D / 2D Random sampling ](https://michal-kolodziejczyk.shinyapps.io/projekt2/)

# Topic: 2D Random sampling 

 

This application illustrates the differences between the "Monte Carlo" and "Latin Hypercube Sampling" (LHS) sampling methods for two real variables. It also familiarizes users with the probability distributions used for continuous variables: 

Gauss, 

Gamma,  

Log-Normal, 

Weibull,     

Beta, 

Uniform.    

 

The choice of distributions was dictated by the fact that the Gaussian normal distribution spans values from negative to positive infinity. The Gamma, Log-Normal, Weibull, and Beta distributions cover only positive values, so they are better suited for modeling the distribution of physical quantities, especially when these quantities are only slightly greater than zero. These distributions are often asymmetric and right-skewed. 

 

 

The application was developed in VS Code using Quarto. Python libraries used: 

shiny, 

shinywidgets, 

plotly, 

pandas, 

numpy , 

scipy, 

python-i18n. 

 
