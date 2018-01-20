# Friday

## Introduction
FRIDAY是一个分布式的爬虫框架. 它根据用户自定义的任务文件结合不同的任务参数来收集数据.

## TOC
* [Merits](merits)
* [Modules](modules)
* [Task Definition Format](Task-definition-format)

## Pre-Requisites
* Kafka
* Spring Boot/Data/Batch/Integration
* Cassandra(as Persistence Database)
* Redis(as Cache)
* MySQL(as Task Management Database)


## Terminology
#### Task(T)
Task由一个固定格式的文件定义, 主要包含了爬虫的目标以及如何获取目标中的感兴趣的数据.
#### Task Instance(TI)
Task Instance 是Task和特定的Task Param(TP)结合. 参数包括例如参数执行的频率, 终止条件以及Task所需的特定设定.
#### Task Execution(TE)
Task Execution指的是Task Instance的一次执行.

## Reference:
1. 一个用Python写的爬虫, 同样适用JSON文件格式来定义任务: https://github.com/princehaku/pyrailgun