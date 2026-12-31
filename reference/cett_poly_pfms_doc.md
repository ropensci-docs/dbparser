# Carriers/ Enzymes/ Targets/ Transporters Polypeptide PFAMS parsers

Extract descriptions of identified polypeptide PFAMS targets, enzymes,
carriers, or transporters.

## Usage

``` r
carriers_polypeptides_pfams()

enzymes_polypeptides_pfams()

targets_polypeptides_pfams()

transporters_polypeptides_pfams()
```

## Value

a tibble with 4 variables:

- name:

  The sequence of the associated gene.

- identifier:

- polypeptide_id:

  polypeptide id

- carrier_id/ enzyme_id/ target_id/ transporter_id:

  ID of the parent carrier, enzyme, target or transporter
