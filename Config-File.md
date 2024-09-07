### Editing the `config.yml` File

The `config.yml` file is the central configuration file for this repository. It allows you to specify various settings related to your organism, CPU usage, structural data, metabolism, core genome analysis, offtarget analysis, DEG (Database of Essential Genes) analysis, localization, and metadata. Follow these steps to correctly fill out this file:

1. **Organism Information:**
   - `organism.name`: Enter a short alias/name for your genome without spaces. Example: `PAO`.
   - `organism.tax_id`: Fill in the NCBI Taxonomy ID of your organism's species. Example: 287 for Pseudomonas aeruginosa. This is used to obtain the genomes for calculating the core genome.
   - `organism.gbk_file`: Provide the path to the GenBank (GBK) file of your genome.

2. **CPU Usage Preferences:**
   - `cpus`: Specify the number of CPUs to be used for running this pipeline. Set to `None` if not specified.

3. **Structures:**
   - `structures`: Set to `True` if structural data is to be used; otherwise, set to `False`.
   - `proteome_uniprot`: If `structures` is enabled, provide the proteome ID from UniProt.

4. **Core Genome Analysis:**
   - `core`: Set to `True` if core genome analysis is required; otherwise, set to `False`.
   - `roary`: Enable Roary for core genome analysis by setting this to `True`.
   - `corecruncher`: Enable CoreCruncher by setting this to `True`. Provide the path to the CoreCruncher script under `corecruncher_script`.

5. **Metabolism:**
   - `metabolism`: Set to `True` if metabolic data is to be analyzed; otherwise, set to `False`.
   - Provide paths to your SBML file, chokepoint file, and smarttable file if metabolism is enabled.

   **Note:** To get help on how to generate these files, please read the tutorials in the `tutorial` folder.

6. **Offtarget Analysis:**
   - `offtarget.human`: Set to `True` to enable human offtarget analysis.
   - `offtarget.microbiome`: Set to `True` to enable microbiome offtarget analysis.
   - If microbiome offtarget analysis is enabled, specify identity and coverage filters.

7. **DEG Analysis:**
   - `deg`: Set to `True` to enable DEG analysis.
   - Specify identity and coverage filters if DEG analysis is enabled.

8. **Localization:**
   - `psortb`: Set to `True` to enable localization analysis. Specify the gram type (`n`, `p`, or `a`).

9. **Metadata:**
   - `metadata`: Set to `True` if you have additional metadata tables to include.
   - Provide a list of paths to your metadata tables under `meta_tables`.

### Validating and Viewing the Configuration

After editing the `config.yml` file, you can use the `configuration.py` script to validate and print the configuration. This will help you ensure that everything is loaded correctly.

#### Steps:

1. **Run the Configuration Script:**
   - In your terminal, navigate to the repository directory and run the following command:
     ```bash
     python configuration.py
     ```

2. **Validation:**
   - The script will first validate that all the required keys are present in the `config.yml` file. If any required key is missing, an error will be raised.

3. **View the Loaded Configuration:**
   - After validation, the script will print the loaded configuration details, allowing you to verify that everything is set up correctly.