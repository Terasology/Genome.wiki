## Implementing Genome Into Your Own Module
**Read "[How does it work?](https://github.com/Terasology/Genome/wiki/How-does-it-work%3F)" first**

1. You need to have mechanics for breeding or mating, it can utilise the Events or Entity System.
2. You need to add Genome Component to breeding organisms.
3. Set the "_genomeId_" of organisms. Different types of organism have different genomeId.
4. Set the "_genes_" of organisms.
5. During the production of offspring, send the event "_OnBreed_" and passing the parents and offspring in order to combine parents' genes according to "_breeding algorithm_" and add the newly created Genome Component -- created based from genes of parents -- to the offspring.

You now can use genes of an organism to determine its appearance, trait or ability.

**For example, see [WildAnimalsGenome Module](https://github.com/Terasology/WildAnimalsGenome) which uses Genome to make a deer's speed dependent on its genes**