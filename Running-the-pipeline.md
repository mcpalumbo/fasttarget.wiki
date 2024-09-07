### Running the FastTarget Pipeline

Once you have set up the configuration file, you can run the FastTarget pipeline using the `fasttarget.py` script.

#### Steps:

1. **Run the FastTarget Script:**
   - In your terminal, navigate to the repository directory and run the following command:
     ```bash
     python fasttarget.py
     ```

   **Note:** If you want to run the pipeline with your own config file, you can use the following command:
   ```bash
   python fasttarget.py --config_file mi_config.yml
   ```
The results are stored in a file called `results_table.tsv` in the folder of your organism. This file contains the following columns:

- `gene`: Locus_tag ID.
- `betweenness_centrality`: Measure of the protein's centrality within the network.
- `edges`: Number of edges connected to the protein in the network.
- `chokepoints`: Indication of whether the protein is a chokepoint.
- `uniprot`: Identifier of the protein in the UniProt database.
- `druggability_score`: Druggability score assigned by FPocket to the best binding pocket.
- `pocket`: Best binding pocket of the protein.
- `structure`: Structure containing the best pocket (could be an AlphaFold model or a PDB crystal structure).
- `core_roary`: Indication of the protein's presence in the core genome according to Roary.
- `core_corecruncher`: Indication of the protein's presence in the core genome according to CoreCruncher.
- `human_offtarget`: BLASTp hit in the human proteome.
- `gut_microbiome_offtarget`: This score is calculated based on the number of hits in the microbiota and is normalized. A value of 1 indicates that there are at least 1000 BLASTp hits.
- `hit_in_deg`: BLASTp hit in the Database of Essential Genes (DEG).
- `psortb_localization`: Predicted localization of the protein based on PSORTb analysis.
- `metadata`: Each metadata table should have its own column.
