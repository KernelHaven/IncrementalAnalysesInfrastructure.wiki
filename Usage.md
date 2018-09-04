IncrementalAnalysesInfrastructure only provides the infrastructure for executing incremental analyses. It only contains a dummy analysis class that does only extract code, variability and build model but does not perform any analyses on them. To use the incremental infrastructure with KernelHaven, you need to download ```IncrementalAnalysesInfrastructure.jar```  from the releases section and place it into the plugins-folder of KernelHaven

The incremental infrastructure does require [ComAn](https://github.com/SSE-LinuxAnalysis/ComAn/releases) to extract variability information from commits/diff-files. Therefore ```ComAn.jar``` needs to be placed in the plugin-folder of KernelHaven as well. Although other versions might work, we use version 1.0 (Initial Release) of the ComAn plugin.

In order to benefit from the infrastructure, you need to use it in conjunction with Analysis plugins developed for this infrastructure. If you want to write your own plugins, the class HybridCacheAdapter helps you to adjust existing KernelHaven plugins to run incrementally. Furthermore the following incremental analysis-plugins have been developed:

* [IncrementalDeadCodeAnalysis](https://github.com/KernelHaven/IncrementalDeadCodeAnalysis) (This is an adaptation of the [UndeadAnalyzer](https://github.com/KernelHaven/UnDeadAnalyzer) plugin for KernelHaven using the HybridCacheAdapter)

An incremental analysis uses a git-diff file as main input. This git-diff file should describe new changes that are introduced to the files within the source_tree directory. It is automatically applied to the files within that directory. The git-diff file used as input should be generated using the options ```--no-renames```, ```--binary``` and ```-U100000```. An example for this would be the following command line call:
```
git diff --no-renames --binary -U100000 oldCommitHash newCommitHash
```

The following snippet shows an example for the configuration-file of an incremental analysis. It only shows the portion describing analysis parameters, as the parameters for extractors and general pipeline parameters remain the same as usual in KernelHaven.

```
##############################
#     Analysis Parameters    #
##############################
analysis.class = net.ssehub.kernel_haven.incremental.analysis.DoNothingAnalysis
incremental.hybrid_cache.dir = hybrid_cache/

# Defines whether the line-information should be updated
# for files which are not considered for extraction. Default: false
incremental.lines.update_lines = true

# Defines whether information on variability changes should
# be extracted from the diff file. 
# Should be set to true when using any filters that process
# variability change information. Default: false
incremental.variability_analyzer = true

# Path to git diff file
incremental.input.source_tree_diff = git.diff

# The preparation class is mandatory! This must always be set to the same class for incremental analyses.
preparation.class.0 = net.ssehub.kernel_haven.incremental.preparation.IncrementalPreparation

# 
incremental.diff_analyzer_class = net.ssehub.kernel_haven.incremental.diff.analyzer.VariabilityDiffAnalyzer

# Filters can be set individually per model. 
# Included filters are VariabilityChangeFilter, ChangeFilter, DefaultFilter
incremental.code.filter = net.ssehub.kernel_haven.incremental.preparation.filter.VariabilityChangeFilter
incremental.build.filter = net.ssehub.kernel_haven.incremental.preparation.filter.VariabilityChangeFilter
incremental.variability.filter = net.ssehub.kernel_haven.incremental.preparation.filter.VariabilityChangeFilter
```