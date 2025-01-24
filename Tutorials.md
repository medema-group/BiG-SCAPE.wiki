Tutorials

This section contains a few simple use case tutorials that are meant to get a beginner user started with BiG-SCAPE 2. However, this is by all means not a comprehensive list of all the functionality that BiG-SCAPE 2 offers. 

### BiG-SCAPE Cluster

[Install BiG-SCAPE](Installing-and-Running-BiG-SCAPE) and download (and unzip) this [dataset](https://zenodo.org/records/14446826).

Now lets actually run BiG-SCAPE 2. The first command should take approximately 1 minute, and will let you explore both a mix bin, where all BGC records are compared to each other in a pairwise manner, as well as antiSMASH product category based bins, where BGC records are grouped by their respective categories. Let [this section](BiG-SCAPE-Workflows#output-interactive-visualization) be your guide in these explorations.

```
bigscape cluster -i JK1_tutorial/ -o JK1_tutorial_out -p pfam/Pfam-A.hmm --mix
```

Now let's add a few higher distance cutoffs, and see how the GCF architectures might change.

```
bigscape cluster -i JK1_tutorial/ -o JK1_tutorial_out -p pfam/Pfam-A.hmm --mix --gcf-cutoffs 0.5,0.8
```

With the next command you will re-run the same dataset, but this time using the `protocluster` [record type](antiSMASH-Record-Types), instead of the default `region`. Try finding the GCFs that are linked by topological links. (Hint: you need to search in the `mix` bin). To help us find this run quicker in the UI’s Run dropdown, we will also add a label.

```
bigscape cluster -i JK1_tutorial/ -o JK1_tutorial_out -p /pfam/Pfam-A.hmm --mix --record-type protocluster --label protocluster
```

### BiG-SCAPE Query

With `bigscape query` you can provide BiG-SCAPE with a query BGC record, and use BiG-SCAPE to find all other records that share similarity to the query BGC. For this tutorial, we have just selected a random `.gbk` record from the same dataset we are already using.

`bigscape query` will collectively see all other input and reference (user defined and/or MIBiG ) `.gbk` records as references, so you don’t need to worry about restructuring your file system.

Try running the following query command, and explore the output. Can you find your query node? (Hint: its border is highlighted).

```
bigscape query -i JK1_tutorial/ -o JK1_tutorial_out -p pfam/Pfam-A.hmm --query_bgc_path JK1_tutorial/Other_records/JCM_4504.region30.gbk
```

The previous `bigscape query` run will only calculate distances between the query record, and all other records. With the `--propagate` flag, BiG-SCAPE 2 will not only make this first set of comparisons, but will follow this by an iterative set of reference-vs-reference comparisons which will effectively ‘propagate’ the connected component until no more edges are created. Give the command below a try and see if you can spot the differences.

```
bigscape query -i JK1_tutorial/ -o JK1_tutorial_out -p pfam/Pfam-A.hmm --query_bgc_path JK1_tutorial/Other_records/JCM_4504.region30.gbk –propagate
```

Finally, `bigscape query` can also be used with any specific [record type](antiSMASH-Record-Types). In the case that we select a record type other than `region`, we must also 

```
query -i JK1_tutorial/ -o JK1_tutorial_out -p pfam/Pfam-A.hmm --query_bgc_path JK1_tutorial/Other_records/JCM_4504.region30.gbk --record_type protocluster --query_record_number 2
```

### BiG-SCAPE Benchmark

`bigscape benchmark` is designed for checking how well BiG-SCAPE groups BGCs into families, provided you, the user, has a curated/predefined set of BGC -> GCF assignments. Furthermore, `bigscape benchmark` has only been developed to work with a `bigscape cluster` `mix` mode run, in which the input BGC records are compared in an all-vs-all manner. So let’s first re-run `bigscape cluster`.

```
bigscape cluster -i JK1_tutorial/ -o JK1_tutorial_out_mix -p pfam/Pfam-A.hmm --mix --classify none
```

In the tutorial folder, we have already provided you with a random subset of GCF assignments, you will use these to run `bigscape benchmark`. Have a look at the [output description](BiG-SCAPE-Workflows#output) and explore the output.

```
bigscape benchmark --BiG_dir JK1_tutorial_out_mix -o JK1_tutorial_benchmark_out --GCF_assignment_file JK1_tutorial/JK1_GCF_assigmnents.tsv
```

Also explore if running `bigscape cluster` with any other settings (cutoffs, alignment or extend modes, etc) will give you better or worse benchmark scores.

### BiG-SCAPE SQLite DB 

If you have made it to this part of the tutorial, you might have noticed that some runs took longer than other runs. This is due to the fact that BiG-SCAPE 2 makes use of an SQLite database and can re-use already processed files and calculated distances. This also means that to get full access to BiG-SCAPE 2’s output data, interacting with this SQLite DB becomes paramount.

To aid with this process, we have compiled a small list of SQL queries that we have found useful in the past. In any case, if you are completely new to SQL, we advise doing some SQL specific tutorials first.

We assume that you have a DB browser already installed, and are exploring any of the DBs generated in the tutorials above.

#### Selecting all records from a (list of) families

From the JK1_tutorial_out_mix.db, lets pick families FAM_00022 (id: 22) and FAM_00021 (id: 21). Run the command and check if the selected records are what you expected.

```
SELECT gbk.path, bgc.record_type, bgc.record_number, bgc.product, bgc.category, fam.family_id
FROM gbk
INNER JOIN bgc_record AS bgc ON bgc.gbk_id==gbk.id
INNER JOIN bgc_record_family as fam ON bgc.id==fam.record_id
WHERE fam.family_id IN (22,21)
```

#### Selecting a complete distance set of distances below a certain cutoff

```
SELECT gbk1.path, bgc1.record_type, bgc1.record_number, gbk2.path, bgc2.record_type, bgc2.record_number, distance jaccard, adjacency, dss, edge_param_id, lcs_a_start, lcs_a_stop, lcs_b_start, lcs_b_stop, ext_a_start, ext_a_stop, ext_b_start, ext_b_stop, reverse, lcs_domain_a_start, lcs_domain_a_stop, lcs_domain_b_start, lcs_domain_b_stop, params.weights, params.alignment_mode, params.extend_strategy
FROM distance
INNER JOIN bgc_record AS bgc1 ON bgc1.id==distance.record_a_id
INNER JOIN bgc_record AS bgc2 ON bgc2.id==distance.record_b_id
INNER JOIN gbk AS gbk1 ON gbk1.id==bgc1.gbk_id
INNER JOIN gbk AS gbk2 ON gbk2.id==bgc2.gbk_id
INNER JOIN edge_params AS params ON distance.edge_param_id==params.id
WHERE distance.distance<0.5
ORDER BY distance.distance
```

#### Investigate the effect of run parameters on pair comparable region and distance

```
SELECT gbk1.path, bgc1.record_type, bgc1.record_number, gbk2.path, bgc2.record_type, bgc2.record_number, distance, jaccard, adjacency, dss, edge_param_id, lcs_a_start, lcs_a_stop, lcs_b_start, lcs_b_stop, ext_a_start, ext_a_stop, ext_b_start, ext_b_stop, reverse, lcs_domain_a_start, lcs_domain_a_stop, lcs_domain_b_start, lcs_domain_b_stop, params.weights, params.alignment_mode, params.extend_strategy
FROM distance
INNER JOIN bgc_record AS bgc1 ON bgc1.id==distance.record_a_id
INNER JOIN bgc_record AS bgc2 ON bgc2.id==distance.record_b_id
INNER JOIN gbk AS gbk1 ON gbk1.id==bgc1.gbk_id
INNER JOIN gbk AS gbk2 ON gbk2.id==bgc2.gbk_id
INNER JOIN edge_params AS params ON distance.edge_param_id==params.id
ORDER BY bgc1.id, bgc2.id, edge_param_id
```

_If you would like to only see pairs that include one or more specific bgc records, or specific distance thresholds, you can play with the WHERE clauses, such as:_

```
WHERE distance.distance<0.9
AND gbk1.path LIKE '%AC-40.region14%'
```

#### Select pairs that have unique distances across diverging run parameters

```
SELECT distance.record_a_id, gbk1.path, bgc1.product, distance.record_b_id, gbk2.path, distance.distance, distance.edge_param_id, distance.ext_a_start, distance.ext_a_stop, distance.ext_b_start, distance.ext_b_stop 
FROM distance
INNER JOIN bgc_record AS bgc1 ON distance.record_a_id==bgc1.id
INNER JOIN gbk AS gbk1 ON gbk1.id==bgc1.gbk_id
INNER JOIN bgc_record AS bgc2 ON distance.record_b_id==bgc2.id
INNER JOIN gbk AS gbk2 ON gbk2.id==bgc2.gbk_id
GROUP BY distance.record_a_id, distance.record_b_id, distance.distance
HAVING COUNT(*)==1
ORDER BY distance.record_a_id, distance.record_b_id, edge_param_id
```

#### Selecting a complete distance between two BGC records

```
SELECT gbk1.path, bgc1.record_type, bgc1.record_number, gbk2.path, bgc2.record_type, bgc2.record_number, distance, jaccard, adjacency, dss, edge_param_id, lcs_a_start, lcs_a_stop, lcs_b_start, lcs_b_stop, ext_a_start, ext_a_stop, ext_b_start, ext_b_stop, reverse, lcs_domain_a_start, lcs_domain_a_stop, lcs_domain_b_start, lcs_domain_b_stop
FROM distance
INNER JOIN bgc_record AS bgc1 ON bgc1.id==distance.record_a_id
INNER JOIN bgc_record AS bgc2 ON bgc2.id==distance.record_b_id
INNER JOIN gbk AS gbk1 ON gbk1.id==bgc1.gbk_id
INNER JOIN gbk AS gbk2 ON gbk2.id==bgc2.gbk_id
WHERE gbk1.path LIKE '%NS1.region14%'
AND gbk2.path LIKE '%JCM_4504.region30%'
```

_If you would like to also specify the record type and number, add the section below to the query above._

```
AND bgc1.record_type == 'protocluster'
AND bgc2.record_type == 'protocluster'
AND bgc1.record_number== '2'
AND bgc2.record_number== '2'
```

### Loading BiG-SCAPE output into Cytoscape

Let’s do one more run, this time making sure to include singleton nodes in the output visualization.

```
bigscape cluster -i JK1_tutorial/ -o JK1_tutorial_out_mix/ -p /pfam/Pfam-A.hmm --mix --classify none --include_singletons
```

To visualize the entire network, with its singletons, toggle `Visualize all` in the Network section of the [output visualization](BiG-SCAPE-Workflows#output-interactive-visualization).

Import the `.network` file as a network
Adjust the Column types of the following columns:

-  GBK_a: Source Node
-  Record_Type_a: Source Node Attribute
-  Record_Number_a: Source Node Attribute
-  ORF_coords_a: Source Node Attribute

- GBK_b: Target Node
- Record_Type_b: Target Node Attribute
- Record_Number_b: Target Node Attribute
- ORF_coords_b: Target Node Attribute

- All remaining columns: Edge Attribute

_Note: Whenever working with record type other than `region`, the source and target nodes will be `Full_name_a` and `Full_name_b`, as these correspond to the subrecords in each GBK._

Import the `clustering_cutoff.tsv` file also as a network, in the same network collection

Adjust the Column types of the following columns:
- GBK: Source Node
- All other columns: Source Node Attribute

Select both created networks and use the Merge option in Tools to union-merge them, which will create a third, merged network.

Import the `record_annotations.tsv` as a node table. Now you have all attributes from this file available to use for filtering, coloring, etc.

If these are available, loading topological links can be done with the `topolinks.network` tsv file. This file is an edge list in which nodes are records and edges are topological links.

To do this, follow these steps:
- Import the `topolinks.network`as a network. Follow source and target node considerations as above. Do not change the 'Type' annotation.
- Select the topolinks network as well as the previously created merged network, and union-merge these two.
- Select the newly merged network.
- Go to Style, and select edge at the bottom tab.
- Change the `column` to 'interaction', `mapping` type to 'disrete mapping', and `topoly` to 'dash', and make sure `interacts with` is set to 'solid'. 