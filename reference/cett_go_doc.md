# Carriers/ Enzymes/ Targets/ Transporters Polypeptide GO Classifier parsers

Extract descriptions of identified polypeptide go classifier for
targets, enzymes, carriers, or transporters.

## Usage

``` r
carriers_polypeptides_go()

enzymes_polypeptides_go()

targets_polypeptides_go()

transporters_polypeptides_go()
```

## Value

a tibble with 4 variables:

- category:

- description:

- polypeptide_id:

  polypeptide id

- carrier_id/ enzyme_id/ target_id/ transporter_id:

  ID of the parent carrier, enzyme, target or transporter
