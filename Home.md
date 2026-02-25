# PACHA Documentation

**Precipitation Analysis & Correction for Hydrological Applications**

A Python package for precipitation data fusion and analysis, combining data from
satellites, weather radars, rain gauges, and commercial microwave links for
improved precipitation estimation.

## Package Structure

### Core Modules

- [[pacha.core|core]]

### pacha.L1_processing

- [[pacha.L1_processing.common|L1_processing-common]]
- [[pacha.L1_processing.radar|L1_processing-radar]]

### pacha.L2_processing

- [[pacha.L2_processing.daily_accumulation|L2_processing-daily_accumulation]]
- [[pacha.L2_processing.radar|L2_processing-radar]]

### pacha.L3_processing

- [[pacha.L3_processing.regrid|L3_processing-regrid]]
- [[pacha.L3_processing.spatial_interpolation|L3_processing-spatial_interpolation]]

### pacha.analysis

- [[pacha.analysis.data_extraction|analysis-data_extraction]]

### pacha.data_sources

- [[pacha.data_sources.cml_readers|data_sources-cml_readers]]
- [[pacha.data_sources.gauges_funceme_csv|data_sources-gauges_funceme_csv]]
- [[pacha.data_sources.gauges_meteofrance|data_sources-gauges_meteofrance]]
- [[pacha.data_sources.pyart_loaders|data_sources-pyart_loaders]]
- [[pacha.data_sources.radar_loaders|data_sources-radar_loaders]]
- [[pacha.data_sources.satellite_loaders|data_sources-satellite_loaders]]

### pacha.merging

- [[pacha.merging.quantile_matching|merging-quantile_matching]]
- [[pacha.merging.spp_correction|merging-spp_correction]]

### pacha.utils

- [[pacha.utils.file_utils|utils-file_utils]]
- [[pacha.utils.geospatial|utils-geospatial]]
- [[pacha.utils.instruments|utils-instruments]]
- [[pacha.utils.metrics|utils-metrics]]
- [[pacha.utils.ml_utils|utils-ml_utils]]
- [[pacha.utils.scores|utils-scores]]
- [[pacha.utils.temporal|utils-temporal]]
- [[pacha.utils.visualisation|utils-visualisation]]

### pacha.visualisation

- [[pacha.visualisation.geospatial|visualisation-geospatial]]
- [[pacha.visualisation.statistical|visualisation-statistical]]

## Quick Links

- [Installation Guide](https://github.com/rzambranap/PACHA#installation)
- [Quick Start](https://github.com/rzambranap/PACHA#quick-start)
- [Contributing](https://github.com/rzambranap/PACHA#contributing)
