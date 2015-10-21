
## Introduction 简介

This page describes the metrics used in the engineering development. These metrics are designed to track the how effective the team works and provide tools to guide development team (as well PM, because we are agile team) continuous improvement. The data to calculate the metrics come from the project management tool targetprocess.

本文介绍了开发团队在开发过程中所使用的指标。这些指标主要用来跟踪开发团队工作的的有效性，是指导开发(连同产品)持续改进的工具。
用来计算指标的数据来自于项目管理工具 target process。

[Team](https://www.ylly.com/staff/team/)
[Team A](https://www.ylly.com/staff/team/A/)
[Team B](https://www.ylly.com/staff/team/B/)

## Burn-down chart  燃尽图

燃尽图用来跟踪项目实际开发进度于计划开发进度的差别。。

目前该图有如下特点：

* 燃尽图按照每个MVI来组织。燃尽计划的起始时间根据项目需要指定。燃尽计划的终止时间由MVI的Scope和团队开发速度来推出。
* 每天都打一点，反应每天进度的变化.
* target process 的变化会实时反映到燃尽图

需要改进的地方：

* 目前燃尽图不能反应在MVI开发过程中，临时增加的US的影响。

## Metrics -- 指标

## Flow Efficiency 工作流效率
工作流效率是团队使用的主要指标。它的计算方法为
`Work Time /(Wait Time + Work Time) (%)`

对于一个US来说，它表示了该US在从开始到最终交付，团队投入的的时间占总时间长度的比例。100%表示该团队在整个过程中，一直在处理，没有任何的等待(浪费).

记入工作时间(Work Time)的状态为：
* In Progress
* In Review
* Fix Code
* Fix Bugs
* In Testing

记入等待时间(wait time)的状态为：
* stuck
* ready for review
* ready to merge 
* ready for testing
* launchpad
* deployed 

注意：

除了deployed 状态， 以上大部分状态由开发团队来负责。在一个US进入deployed状态以后，为了减少等待时间造成的浪费，开发要及时通知PM来验收，PM 在得到通知以后，也要及时验收。


## Velocity 速度

速度显示了一个MVI所完成的所有US的大小(PT数)和解决的bug的总的大小(PT数的和). 我们的工具目前显示10个迭代的数据，以方便比较和查看趋势。


## Cycle Time 交付周期

该指标衡量了一个US从开始到结束总的时间(剔除了周末). 

为了衡量一个迭代的交付周期，我们采用了平均US交付周期，即该迭代所有US的交付周期的平均值。

这个值的缺点是抹杀了比较大的US和小的US的区别，无法做进一步的分析。后面会按照不同的US的大小，给出不同的平均交付周期，以便能提供更好的指导。


## Quality Scores



## Story and Bugs Count

 