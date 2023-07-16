# Metabolic Pathway Presence Heatmap
This project generates a heatmap for the presence of metabolic pathways across different species within a given genus. The heatmap is visualized as a PDF file, and the underlying data is saved as a CSV file. The data is fetched from the KEGG (Kyoto Encyclopedia of Genes and Genomes) API.

## Prerequisites
To run this project, you will need Python 3.6 or later and the following Python packages:

+ pandas
+ numpy
+ seaborn
+ matplotlib
+ requests
You can install these packages using pip:

```
pip install pandas numpy seaborn matplotlib requests
```


## Usage
Run the script from the command line by providing the genus name, output CSV filename, and output PDF filename:

```
python heatmap.py Vibrio matrix.csv heatmap.pdf
```
Replace "Vibrio" with the genus name you want to analyze, and "matrix.csv" and "heatmap.pdf" with your desired output file names.

Alternatively, you can run the script from an IDE such as VSCode. If you do not provide command-line arguments, the script will use default parameters: "Vibrio" for the genus name, "matrix.csv" for the output matrix CSV, and "heatmap.pdf" for the output heatmap PDF.

## Output
The script generates two output files:

1. A CSV file containing a matrix representation of the presence of metabolic pathways across different species within the specified genus.
2. A PDF file with a heatmap visualization of the data.

## Author

This project was developed by Yiheng Du.

### Education and Qualifications

Research School of Biology, Australian National University (ACT, ACT, AU)

2023 to 2024 | Master (Quantitative Biology and Bioinformatics)

Education details: [Link](https://www.anu.edu.au/)

Research School of Biology, Australian National University (ACT, ACT, AU)

2020 to 2023 | Bachelor (Quantitative Biology and Bioinformatics)

Education details: [Link](https://www.anu.edu.au/)

Shandong University of Science and Technology (Weihai, Shandong, CN)

2019 to 2023 | Bachelor (Biology)

Education details: [Link](http://www.sdust.edu.cn/)

## References

The associated article by Yiheng Du has been published and can be accessed through the following link:
https://doi.org/10.1101/2023.06.27.546232
