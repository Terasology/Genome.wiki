## Implementing Genome Into Your Own Module
**Read "How does it work?" first**

1. You need to have mechanics for breeding or mating, it can utilise the Events or Entity System.
2. You need to add Genome Component to breeding organisms.
3. Set the "_genomeId_" of organisms.
4. Set the "_genes_" of organisms.
5. During the production of offspring, send the event "_OnBreed_" and passing the parents and offspring in order to combine parents' genes according to "_breeding algorithm_" and add the newly created Genome Component -- created based from genes of parents -- to the offspring.

**See [WildAnimalsGenome Module](https://github.com/Terasology/WildAnimalsGenome) for example**