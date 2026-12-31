# Carriers/ Enzymes/ Targets/ Transporters Polypeptide Synonyms parsers

Extract descriptions of identified polypeptide synonyms for targets,
enzymes, carriers, or transporters.

## Usage

``` r
carriers_polypeptides_syn()

enzymes_polypeptides_syn()

targets_polypeptides_syn()

transporters_polypeptides_syn()
```

## Value

a tibble with 3 variables:

- synonym:

- polypeptide_id:

  polypeptide id

- carrier_id/ enzyme_id/ target_id/ transporter_id:

  ID of the parent carrier, enzyme, target or transporter
