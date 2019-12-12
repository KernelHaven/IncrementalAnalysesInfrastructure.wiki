## Non-Incremental Analyses in KernelHaven
![KernelHaven](media/KernelHaven.png)

The execution of an analysis in KernelHaven in most cases can be broken down into two mandatory phases as shown in the figure above. In the Extraction-Phase, KernelHaven extracts models from the codebase. In the Analysis-Phase, the resulting models are used to compute the analysis results.

## Incremental Analyses in KernelHaven
![KernelHaven](media/KernelHavenIncremental.png)
The Analysis- and Extraction-Phase are also present for the incremental infrastructure. However, with the incremental infrastructure, there are additional mandatory tasks which get executed in two more phases - the Preparation-Phase and the Post-Extraction-Phase. The resulting four phases are visualized in the figure above.

The Preparation-Phase is the first phase in an incremental analysis. Its purpose is to update the codebase and reduce the number of files that the extraction has to run on. This reduces computational effort when running the extractors as some parts of the codebase may not need to be processed again. Instead the result of previous extractions may be reused. In fact some (or all) of the extractors might not even need to be executed at all if the files they work with did not change. For the code model, KernelHaven allows the configuration-object to define which files the extractor should run on. Therefore the configuration gets modified to activate or deactivate extractors and to define the relevant subset of files for the code extractor. Those modifications happens in the Preparation-Phase before the Extraction-Phase starts.

But even before any filtering on the artifacts in the codebase happens, the incremental infrastructure ensures that the codebase represents the increment that is to be analyzed. This is possible to achieve by using a git-diff file describing changes to the codebase. In order to allow for reuse of existing extractors, the changes need to be applied to the codebase on the filesystem. This is because the extractor-plugins for KernelHaven work based on access to the filesystem and can not work with data streams.

Because of the filtering performed in the Preparation-Phase, the analysis may not simply run on the result of the extractors directly as the result is not necessarily a complete representation of all three models. Therefore the result is merged with the results of previous extractions. After merging, our infrastructure makes the resulting code, build and variability model available to the analysis through the HybridCache.

The HybridCache is managed in the Post-ExtractionPhase. The HybridCache is a modified implementation of the cache-system, that the main infrastructure of KernelHaven uses. This HybridCache allows storage of and access to two versions of the code, build and variability model. It guarantees that the previous code, build and variability model can be restored.

The analysis itself then has access to the current and previous model, can request only changed parts of the models or complete models and may perform comparisons between the models on its own.
