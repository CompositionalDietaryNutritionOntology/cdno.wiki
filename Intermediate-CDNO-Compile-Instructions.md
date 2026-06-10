# Branch and Merge Workflow

CDNO strives to follow best practices as  such we use a branch and merge workflow to made new additions to the project. We encourage CDNO developers to use the following ENVO documentation about a [branch and merge workflow](https://github.com/EnvironmentOntology/envo/wiki/Adding-classes-to-ENVO#envo-editors-daily-work-flow). Make sure to use this (CDNO's) github repo not ENVO's as shown in the linked protocol. 


# Running imports

## Setup

Running imports requires the ODK docker 

Step 1) Make sure to have installed docker (if not already), See the https://www.docker.com/get-started. Docker desktop on a personal computer, (docker hub for a cloud image?).

Step 2) Following the instructions described in the [ODK](https://github.com/INCATools/ontology-development-kit), pull the ODK docker image

```
docker pull obolibrary/odkfull
```

## Run make imports

We can run all existing imports from `cdno/src/ontology` with the following command on unix/linux:

`./run.sh make all_imports`

We can also run individual imports one at a time for example CHEBI with the command:

```
./run.sh make imports/chebi_import.owl
```
**Note** running the CHEBI import requires at least 8 GB ram so it will need to be done either on good laptop or an external server. 

# Steps for compiling CDNO

Run the following protocol from the file path `cdno/src/ontology`

### Merge imports
Prepare input for nutritional_components_framework template, only need to run this after adding new imports

`Run with make_imports`

```
robot merge --input imports/envo_import.owl --input imports/pato_import.owl --input imports/bfo_import.owl --input imports/ro_import.owl --input imports/po_import.owl --input imports/chebi_import.owl annotate --ontology-iri "http://purl.obolibrary.org/obo/cdno/templates/input/imports_merged.owl" --version-iri "http://purl.obolibrary.org/obo/cdno/templates/input/imports_merged.owl" --output templates/input/imports_merged.owl
```

### Compile nutritional_components_framework template

`Run with make_modules`

```
robot template --template templates/nutritional_components_framework.csv -i templates/input/imports_merged.owl --prefix "CDNO:http://purl.obolibrary.org/obo/CDNO_" --prefix "CHEBI:http://purl.obolibrary.org/obo/CHEBI_" --prefix "ENVO:http://purl.obolibrary.org/obo/ENVO_" annotate --ontology-iri "http://purl.obolibrary.org/obo/cdno/modules/intermediate/nutritional_components_framework.owl" --version-iri "http://purl.obolibrary.org/obo/cdno/modules/intermediate/nutritional_components_framework.owl" -o modules/intermediate/nutritional_components_framework.owl
```

If we get some errors running this command like: 
<img width="1377" height="210" alt="Screenshot 2026-06-10 at 11 29 07 am" src="https://github.com/user-attachments/assets/44cd75b4-9eae-4ea3-aff7-e91098bbeb17" />


We need to add some terms that were previously deleted from the NCF template if we want to make changes and delete them from the edit file before we do the release. Otherwise the changes we make are not going to happen, the issue is explained in [#issue109](https://github.com/CompositionalDietaryNutritionOntology/cdno/issues/109)

The terms are: 

CHEBI:23042 "carotene",
CHEBI:28794 "coumarin",
CHEBI:28802 "flavonols",
CHEBI:24698 "hydroxyflavone"


### Compile dietary_material_physical_attribute template

`Run with make_modules`

```
robot template --template templates/dietary_material_physical_attribute.csv -i templates/input/imports_merged.owl --prefix "CDNO:http://purl.obolibrary.org/obo/CDNO_" --prefix "PATO:http://purl.obolibrary.org/obo/PATO_" annotate --ontology-iri "http://purl.obolibrary.org/obo/cdno/modules/intermediate/dietary_material_physical_attribute.owl" --version-iri "http://purl.obolibrary.org/obo/cdno/modules/intermediate/dietary_material_physical_attribute.owl" -o modules/intermediate/dietary_material_physical_attribute.owl
```

### Compile the nutritional_functional_attribute template

`Run with make_modules`

```
robot template --template templates/nutritional_functional_attribute.csv -i templates/input/imports_merged.owl --prefix "CDNO:http://purl.obolibrary.org/obo/CDNO_" --prefix "PATO:http://purl.obolibrary.org/obo/PATO_" annotate --ontology-iri "http://purl.obolibrary.org/obo/cdno/modules/intermediate/nutritional_functional_attribute.owl" --version-iri "http://purl.obolibrary.org/obo/cdno/modules/intermediate/nutritional_functional_attribute.owl" -o modules/intermediate/nutritional_functional_attribute.owl
```

### Compile the dietary_role template

`Run with make_modules`

```
robot template --template templates/dietary_role.csv -i templates/input/imports_merged.owl --prefix "CDNO:http://purl.obolibrary.org/obo/CDNO_" --prefix "BFO:http://purl.obolibrary.org/obo/BFO_" annotate --ontology-iri "http://purl.obolibrary.org/obo/cdno/modules/intermediate/dietary_role.owl" --version-iri "http://purl.obolibrary.org/obo/cdno/modules/intermediate/dietary_role.owl" -o modules/intermediate/dietary_role.owl
```

### Merge imports_merged with nutritional_components_framework

Need this step in order to be able to compile the sugar_derivatives.owl file otherwise some of the labels added to CHEBI terms in the nutritional_components_framework won't be found.

`Run with make_modules`

```
robot merge --input templates/input/imports_merged.owl --input modules/intermediate/nutritional_components_framework.owl annotate --ontology-iri "http://purl.obolibrary.org/obo/cdno/templates/input/imports_NCF_merged.owl" --version-iri "http://purl.obolibrary.org/obo/cdno/templates/input/imports_NCF_merged.owl" --output templates/input/imports_NCF_merged.owl
```


### Compile sugar_derivatives template

`Run with make_modules`

```
robot template --template templates/sugar_derivatives.csv -i templates/input/imports_NCF_merged.owl --prefix "CDNO:http://purl.obolibrary.org/obo/CDNO_" --prefix "CHEBI:http://purl.obolibrary.org/obo/CHEBI_" --prefix "ENVO:http://purl.obolibrary.org/obo/ENVO_"  annotate --ontology-iri "http://purl.obolibrary.org/obo/cdno/modules/sugar_derivatives.owl" --version-iri "http://purl.obolibrary.org/obo/cdno/modules/sugar_derivatives.owl" -o modules/sugar_derivatives.owl
```


### Compile mappings template

`Run with make_modules`

```
robot template --template templates/mappings.csv -i templates/input/imports_merged.owl --prefix "CDNO:http://purl.obolibrary.org/obo/CDNO_" --prefix "CHEBI:http://purl.obolibrary.org/obo/CHEBI_" --prefix "ENVO:http://purl.obolibrary.org/obo/ENVO_" annotate --ontology-iri "http://purl.obolibrary.org/obo/cdno/modules/mappings.owl" --version-iri "http://purl.obolibrary.org/obo/cdno/modules/mappings.owl" -o modules/mappings.owl
```


### Make object property free version of CHEBI

Only need to run this after adding to CHEBI import.

`Run with make_imports`

```
robot remove --input imports/chebi_import.owl --axioms logical annotate --ontology-iri "http://purl.obolibrary.org/obo/cdno/modules/intermediate/chebi_import_axioms_removed.owl" --version-iri "http://purl.obolibrary.org/obo/cdno/modules/intermediate/chebi_import_axioms_removed.owl" --output modules/intermediate/chebi_import_axioms_removed.owl
```


### Make object property free version of ENVO

Only need to run this after adding to ENVO import.

`Run with make_imports`

```
robot remove --input imports/envo_import.owl --axioms logical annotate --ontology-iri "http://purl.obolibrary.org/obo/cdno/modules/intermediate/envo_import_axioms_removed.owl" --version-iri "http://purl.obolibrary.org/obo/cdno/modules/intermediate/envo_import_axioms_removed.owl" --output modules/intermediate/envo_import_axioms_removed.owl
```

### Make object property free version of PATO

Only need to run this after adding to PATO import.

`Run with make_imports`

```
robot remove --input imports/pato_import.owl --axioms logical annotate --ontology-iri "http://purl.obolibrary.org/obo/cdno/modules/intermediate/pato_import_axioms_removed.owl" --version-iri "http://purl.obolibrary.org/obo/cdno/modules/intermediate/pato_import_axioms_removed.owl" --output modules/intermediate/pato_import_axioms_removed.owl
```

### Merge imports, chebi_axiom_removed, and intermediate NCF

`Run with make_modules`

```
robot merge --input modules/intermediate/envo_import_axioms_removed.owl --input modules/intermediate/pato_import_axioms_removed.owl --input imports/ro_import.owl --input modules/intermediate/chebi_import_axioms_removed.owl --input modules/intermediate/nutritional_components_framework.owl --input modules/intermediate/dietary_material_physical_attribute.owl --input modules/intermediate/nutritional_functional_attribute.owl --input modules/intermediate/dietary_role.owl annotate --ontology-iri "http://purl.obolibrary.org/obo/cdno/modules/intermediate/nutritional_components_framework_CHEBI_AP.owl" --version-iri "http://purl.obolibrary.org/obo/cdno/modules/intermediate/nutritional_components_framework_CHEBI_AP.owl" --output modules/intermediate/nutritional_components_framework_CHEBI_AP.owl
```

### Remove unwanted terms from nutritional_components_framework

This step removes the complement of classes in the `NCF_includes.txt`. At the moment `NCF_includes.txt` needs to be updated with the contents of `nutritional_components_framework.csv`. Do so by copying and pasting any new terms from the google sheet to this file. In the future we can try to automate this to pull directly from the google sheet.

Notes: the CDNO prefix is needed to keep (by not removing any) terms in the CDNO namespace. This command also uses the file `RO_includes.txt`, which is a list of RO terms to include. Doing so serves to get rid of unwanted terms when directly importing RO_import into cdno-edit.owl. Instead we get desired RO terms in this step.

`Run with make_modules`

```
robot remove --input modules/intermediate/nutritional_components_framework_CHEBI_AP.owl --prefix "CDNO:http://purl.obolibrary.org/obo/CDNO_" --term-file templates/include/NCF_includes.txt --term-file templates/include/RO_includes.txt --term-file templates/include/BFO_includes.txt --term-file templates/include/PATO_includes.txt --select complement --select classes --signature true annotate --ontology-iri "http://purl.obolibrary.org/obo/cdno/modules/nutritional_components_framework_full.owl" --version-iri "http://purl.obolibrary.org/obo/cdno/modules/nutritional_components_framework_full.owl" --output modules/nutritional_components_framework_full.owl
```

### Compile chemical_concentration DOSDP

```
./run.sh make all_modules
```

### Check for deprecated terms in cdno-edit.owl
Check that the changes you made appear in Protege, after that add the removed terminologies back into the NCF template CHEBI:23042 "carotene", CHEBI:28794 "coumarin", CHEBI:28802 "flavonols", CHEBI:24698 "hydroxyflavone" and run the pipeline again:

We need to check if the deprecated terms are still deprecated (terms mentioned in Issue #101 and Issue #144) after running the pipeline, open the cdno-edit.owl file in protege and check that they are properly deprecated using control + find. If they have to be deprecated again please follow this [guideline](https://ontology-development-kit.readthedocs.io/_/downloads/en/latest/pdf/).


# Preparing a new release

In order to prepare a new CDNO release (after completing all the above steps) run the following command:

```
./run.sh make prepare_release
```

The process for making a release is similar to that in ENVO see directions [here](https://github.com/EnvironmentOntology/envo/wiki/Making-a-release). 

### Check for duplicated concentration terms in the cdno.owl file after a new release

```
robot reason --input cdno.owl --reasoner ELK --equivalent-classes-allowed none
```

If there are duplicated terms, they can be edited in the cdno-edit.owl file and save the file as RDF/XML. Then the command to make the release can be run again and the cdno.owl file will contain the changes made in the cdno-edit.owl file, for more info of how to do this please follow https://ontology-development-kit.readthedocs.io/_/downloads/en/latest/pdf/

The deprecated terms should look like this: 

<img width="1316" alt="Screen Shot 2022-09-22 at 12 15 32 pm" src="https://user-images.githubusercontent.com/25215773/191643599-1540c3b8-840e-4190-9cba-d4c3d8f45e75.png">


# Appendix:

Directory structure from `cdno/src/ontology`:

```
templates/
    sugar_derivatives.csv
    mappings.csv
    nutritional_components_framework.csv
    chemical_concentration.csv
    input/
        imports_merged.owl
        imports_NCF_merged.owl (can maybe remove this and add NCF as import here after compiling nutritional_components_framework.owl)
    include/
        NCF_includes.txt  (can maybe auto gen these pulling from google sheet via script in future)
        RO_includes.txt

modules/
    sugar_derivatives.owl
    nutritional_components_framework_full.owl
    chemical_concentration.owl
    mappings.owl
    intermediate/
        nutritional_components_framework.owl
        chebi_import_axioms_removed.owl
        envo_import_axioms_removed.owl
        nutritional_components_framework_CHEBI_AP.owl
```
