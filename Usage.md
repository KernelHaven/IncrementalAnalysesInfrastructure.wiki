IncrementalAnalysesInfrastructure only provides the infrastructure for executing incremental analyses. It only contains a dummy analysis class that does only extract code, variability and build model but does not perform any analyses on them.

In order to benefit from the infrastructure, you need to use it in conjunction with Analysis plugins developed for this infrastructure. If you want to write your own plugins, the class HybridCacheAdapter helps you to adjust existing KernelHaven plugins to run incrementally. Furthermore the following incremental analysis-plugins have been developed:

* [IncrementalDeadCodeAnalysis](https://github.com/KernelHaven/IncrementalDeadCodeAnalysis)

An incremental analysis uses a git-diff file as main input. This git-diff file should describe new changes that are introduced to the files within the source_tree directory. It is automatically applied to the files within that directory. The following snippet shows an example for the configuration-file of an incremental analysis. It only shows the portion describing analysis parameters, as the parameters for extractors and general pipeline parameters remain the same as usual in KernelHaven.

The git-diff file generated as input should be generated using the options ```--no-renames```, ```--binary``` and ```-U100000```. An example for this would be the following command line call:
```
git diff --no-renames --binary -U100000 oldCommitHash newCommitHash
```


```
##############################
#     Analysis Parameters    #
##############################
analysis.class = net.ssehub.kernel_haven.incremental.analysis.DoNothingAnalysis
incremental.hybrid_cache.dir = hybrid_cache/

# Path to git diff file
incremental.input.source_tree_diff = git.diff

# The preparation class is mandatory! This must always be set to the same class for incremental analyses.
preparation.class.0 = net.ssehub.kernel_haven.incremental.preparation.IncrementalPreparation

# Depending on the filters in use, this can either be set to VariabilityDiffAnalyzer or SimpleDiffAnalyzer.
# The only advantage of SimpleDiffAnalyzer is its speed. Therefore VariabilityDiffAnalyzer is used as default.
incremental.diff_analyzer_class = net.ssehub.kernel_haven.incremental.diff.analyzer.VariabilityDiffAnalyzer

# Filters can be set individually per model. 
# Included filters are VariabilityChangeFilter, ChangeFilter, DefaultFilter
incremental.code.filter = net.ssehub.kernel_haven.incremental.preparation.filter.VariabilityChangeFilter
incremental.build.filter = net.ssehub.kernel_haven.incremental.preparation.filter.VariabilityChangeFilter
incremental.variability.filter = net.ssehub.kernel_haven.incremental.preparation.filter.VariabilityChangeFilter
```