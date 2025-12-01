## Create TPM Heatmap in R
### Install and Load Library
```
library(pheatmap)
```
### Load data

```
# Load data from multiple samples
tpm_matrix <- read.table("tpm_matrix.txt", header=TRUE, row.names=1)

# Log transform (add 1 to avoid log(0))
log_tpm <- log2(tpm_matrix + 1)
```

### Create heatmap
```
pheatmap(log_tpm,
         scale="row",
         clustering_distance_rows="euclidean",
         clustering_distance_cols="euclidean")
```

## Create Bar Plot of Top Genes
### Install and Load Library
```
library(ggplot2)
```

```
# Load merged data
data <- read.table("Merged_file_TC3.txt", header=TRUE, sep="\t")

# Get top 20 genes
top20 <- data[order(-data$TPM),][1:20,]
```

### Create a Bar plot
```
ggplot(top20, aes(x=reorder(product, TPM), y=TPM)) +
  geom_bar(stat="identity", fill="steelblue") +
  coord_flip() +
  labs(title="Top 20 Expressed Genes",
       x="Gene Product",
       y="TPM") +
  theme_minimal()
```