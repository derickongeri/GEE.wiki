# Google Earth Engine Landsat 7 Vegetation Indices (NDVI, MSAVI2, and SAVI) Download Tool

This tool was developed to download vegetation indices derived from Landsat 7 for vegetation gain/loss.
The tool allows you to select a country/region of interest, the index to be computed, and the year for which the specified vegetation index is computed. 

`
    // calculate yearly mean ndvi 
    if (vegetationIndex=='NDVI'){
      function yearlyNDVIMean(year){
    var datasets = dataset.filterDate(year+'-01-01', year+'-12-31')
      // Pre-filter to get less cloudy granules.
      // .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE',50))
      .filterBounds(roi)
      .map(maskL7clouds)
      .mean();
                    
    var ndvi = datasets.expression('(nir- red) / (nir + red)',{
      'nir':datasets.select('B4'),
      'red':datasets.select('B3')
      }
    ).rename('y'+year)
    
    return ndvi}
    var ndviImages = ee.Image.cat(years.map(yearlyNDVIMean))
    
    // indices visualization color ramp 
    var ndvi_visualization = {
    min: -0.22789797020331423, 
    max: 0.3912415762453296,
    palette: 'FFFFFF, CE7E45, DF923D, F1B555, FCD163, 99B718, 74A901, 66A000, 529400,' +
      '3E8601, 207401, 056201, 004C00, 023B01, 012E01, 011D01, 011301'
    };
    
    Map.addLayer(ndviImages.select('y'+yr).clip(roi), ndvi_visualization, 'NDVI_y'+yr)
`
