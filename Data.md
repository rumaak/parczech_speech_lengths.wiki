This projects primary aim is to process and visualize data from the [ParCzech](https://ufal.mff.cuni.cz/parczech) parliamentary dataset. The dataset is too big to store it all in this repository; however, a sample of the dataset is available in the `samples/sample_input` directory.

### Structure
The `ParCzech.ana.xml` file contains the dataset metadata. The dataset itself is split into folders corresponding to individual meetings. These are further divided into sittings and agenda items - possibly multiple XML files for each. This structure is reflected in both folder and file names.