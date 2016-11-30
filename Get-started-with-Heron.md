We assume that you have already understood the architecture and basic concepts, e.g., stream, topology, of Apache Storm.

## First week

### Get a high-level view of Heron

1. Understand the [Architecture overview of Heron](http://twitter.github.io/heron/docs/concepts/architecture/)
2. Read [Heron journal paper](http://sites.computer.org/debull/A15dec/p15.pdf).

## Second week
### Run topology on Heron
1. [Write a heron topology](http://twitter.github.io/heron/docs/developers/java/topologies/).
2. [Run a topology in local mode](http://twitter.github.io/heron/docs/getting-started/).

## Third week
### Understand the scheduling workflow
1. Heron Scheduler interface and its implementation, i.e., Aurora, Local, Mesos Cluster Locally, Slurm Cluster, YARN Cluster

There is no detailed documents found that give a high level description to Heron's scheduler and container. 

## Fourth week
### Understand the execution framework of Heron
1. The data structure and workflow of an Heron ``Executor``;
2. The structure and workflow of ``Stream Manager``;
3. How grouping is decoupled from ``Executor`` in Heron.


