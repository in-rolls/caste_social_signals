# One common possession, two very different income groups

Pew's 2025 survey reports smartphone ownership among US adults:

| Annual household income | Own smartphone |
|---|---:|
| Below $30,000 | 82% |
| $100,000 or more | 97% |

These are the two outer columns of the smartphone row in the household
income table of Pew’s [Mobile Fact Sheet](https://www.pewresearch.org/internet/fact-sheet/mobile/).
The page updates with each survey. This example uses the
[2025 National Public Opinion Reference Survey](https://www.pewresearch.org/2025-national-public-opinion-reference-survey-npors-dataset/),
fielded Feb. 5–June 18, 2025. The four published rates in ascending
income order were 82%, 89%, 96% and 97%.

Using those rounded percentages, ownership alone has binary overlap
`min(.82,.97) + min(.18,.03) = .85`.
With **equally weighted income groups**, optimal classification accuracy is
`(.97 + .18)/2 = .575`: 57.5%, against a 50% baseline.
Among smartphone owners in that balanced comparison, the higher-income share
is `.97/(.97+.82) = 54.2%`.

This calculation illustrates limited information in broad ownership despite a
real group difference. Equal priors are illustrative, not US population shares.
It measures ownership, not iPhone brand, visible model, human accuracy, or caste.
No sampling interval was calculated from the rounded published rates.
