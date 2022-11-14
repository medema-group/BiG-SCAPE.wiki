# BiG-SCAPE classes

By default, BiG-SCAPE will try to separate clusters into eight classes. This is done based on the `product` annotation from antiSMASH (see [here](https://docs.antismash.secondarymetabolites.org/glossary/#clustertypes)). New labels introduced in antiSMASH 5 and 6 are annotated with a superscript.

The rules followed are currently:

| **antiSMASH annotation** | **BiG-SCAPE class** |
| -------- | -------- |
| `t1pks`, `T1PKS`<sup>5</sup> | PKS I |
| `transatpks`, `t2pks`, `t3pks`, `otherks`, `hglks`, `transAT-PKS`<sup>5</sup>, `transAT-PKS-like`<sup>5</sup>, `T2PKS`<sup>5</sup>, `T3PKS`<sup>5</sup>, `PKS-like`<sup>5</sup>, `hglE-KS`<sup>5</sup>, `prodigiosin`  and combinations of these with {`t1pks`, `T1PKS`<sup>5</sup>} or themselves | PKS other   |
| `nrps`, `NRPS`<sup>5</sup>, `NRPS-like`<sup>5</sup>, `thioamide-NRP`<sup>5</sup>, `NAPAA`<sup>6</sup> | NRPS |
| `lantipeptide`, `thiopeptide`, `bacteriocin`, `linaridin`, `cyanobactin`, `glycocin`, `LAP`, `lassopeptide`, `sactipeptide`, `bottromycin`, `head_to_tail`, `microcin`, `microviridin`, `proteusin`, `guanidinotides`, `lanthipeptide`<sup>5</sup>, `lipolanthine`<sup>5</sup>, `RaS-RiPP`<sup>5</sup>, `fungal-RiPP`<sup>5</sup>, `thioamitides`<sup>5.1</sup>, `lanthipeptide-class-i`<sup>6</sup>, `lanthipeptide-class-ii`<sup>6</sup>, `lanthipeptide-class-iii`<sup>6</sup>, `lanthipeptide-class-iv`<sup>6</sup>, `lanthipeptide-class-v`<sup>6</sup>, `ranthipeptide`<sup>6</sup>, `redox-cofactor`<sup>6</sup>, `RRE-containing`<sup>6</sup>, `epipeptide`<sup>6</sup>, `cyclic-lactone-autoinducer`<sup>6</sup>, `spliceotide`<sup>6</sup>, `crocagin` and combinations of these | RiPPs |
| `amglyccycl`, `oligosaccharide`, `cf_saccharide`, `saccharide`<sup>5</sup> and combinations of these | Saccharides |
| `terpene` | Terpene |
| any of {PKS I} + any of {NRPS} | PKS/NRPS Hybrids |
| `acyl_amino_acids`, `arylpolyene`, `aminocoumarin`, `ectoine`, `butyrolactone`, `nucleoside`, `melanin`, `phosphoglycolipid`, `phenazine`, `phosphonate`, `other`, `cf_putative`, `resorcinol`, `indole`, `ladderane`, `PUFA`, `furan`, `hserlactone`, `fused`, `cf_fatty_acid`, `siderophore`, `blactam`, `fatty_acid`<sup>5</sup>, `PpyS-KS`<sup>5</sup>, `CDPS`<sup>5</sup>, `betalactone`<sup>5</sup>, `PBDE`<sup>5</sup>, `tropodithietic-acid`<sup>5</sup>, `NAGGN`<sup>5</sup>, `halogenated`<sup>5</sup>, `pyrrolidine`<sup>6</sup>, `mycosporine-like` and any combined annotation | Others |
| * | < mix > |


## Hybrids

If the `hybrids` mode is enabled, some clusters could be analyzed in different classes (if those are [valid classes](parameters#filter-classes)):

If cluster is the PKS-NRP_Hybrids BiG-SCAPE class: the cluster will also be put in the NRPS class and one of the PKS classes (PKS I or PKS other). If the cluster contains the `t1pks` annotation, it will _always_ be put on the PKS I class.

If the cluster is classified as Others and BiG-SCAPE detects that it's because of a multiple annotation (e.g. `terpene-t1pks`), BiG-SCAPE will also put the cluster in every different individual class.
