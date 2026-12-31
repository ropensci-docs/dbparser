# Drug Reactions Enzymes Parsers

Enzymes involved in metabolizing this drug. Each row is keyed to its
reaction in \`reactions\$general_information\` by \`drugbank_id\`,
\`sequence\`, \`left_drugbank_id\` and \`right_drugbank_id\`.

## Usage

``` r
drug_reactions_enzymes()
```

## Value

a tibble with 7 variables:

- enzyme_id:

  DrugBank ID of the enzyme

- name:

  enzyme name

- uniprot_id:

  UniProt ID of the enzyme

- sequence:

  sequence number of the reaction

- left_drugbank_id:

  substrate of the reaction

- right_drugbank_id:

  product of the reaction

- drugbank_id:

  drugbank id of the drug holding the reaction
