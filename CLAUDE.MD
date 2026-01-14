# AUGeos - Australian Geographic Data Repository

## Project Overview

AUGeos is a repository containing Australian geographic boundary data from the Australian Bureau of Statistics (ABS). This repository stores geospatial data in TopoJSON format for statistical areas across Australia.

## Repository Structure

### Current Files

- `ABS_SA4_2011.json` - TopoJSON file containing Statistical Area Level 4 (SA4) boundaries from the 2011 Australian Statistical Geography Standard (ASGS)

## Data Format

### TopoJSON Structure

The data files are in TopoJSON format, a topological geospatial data format that encodes topology. TopoJSON is an extension of GeoJSON that eliminates redundancy, allowing geographic data to be stored more efficiently.

Key features of the TopoJSON structure:
- **Type**: "Topology" - indicates this is a TopoJSON file
- **Transform**: Contains scale and translate values for coordinate transformation
- **Arcs**: Encoded line segments that define boundaries
- **Objects**: Named geographic features (not visible in preview but typically present)

### Australian Statistical Geography Standard (ASGS)

The ASGS is the framework of statistical areas used by the ABS. SA4s (Statistical Areas Level 4) are:
- Designed for the output of labor force data
- Generally have populations of 100,000 to 300,000 people
- Cover the whole of Australia without gaps or overlaps
- Examples include major regions like "Melbourne - Inner", "Sydney - City and Inner South", etc.

## Working with This Data

### File Characteristics

- **Format**: ASCII text with very long lines (65536+ characters)
- **Size**: Approximately 17 MB
- **Line Terminators**: No line breaks (single-line JSON)
- **Encoding**: Standard ASCII/UTF-8

### Parsing Considerations

When working with these files:
1. The entire JSON is on a single line - line-based tools may not work well
2. Use JSON parsers that can handle large files
3. The TopoJSON format requires special libraries for proper geographic interpretation
4. Coordinates are encoded using the transform (scale + translate) values

### Common Operations

#### Reading the data in Python
```python
import json

with open('ABS_SA4_2011.json', 'r') as f:
    data = json.load(f)

# Access topology info
topology_type = data['type']  # "Topology"
transform = data['transform']
arcs = data['arcs']
```

#### Converting to GeoJSON
Use `topojson-client` or similar libraries to convert to GeoJSON format for broader compatibility.

#### Visualization
Tools like QGIS, D3.js, or Mapbox can visualize TopoJSON files directly.

## Data Source

Australian Bureau of Statistics (ABS)
- Statistical Geography Standards
- 2011 Australian Statistical Geography Standard (ASGS)
- SA4 boundaries

## Use Cases

This data can be used for:
- Choropleth maps showing regional statistics
- Geographic analysis of Australian regions
- Population and demographic visualization
- Regional economic analysis
- Planning and research applications

## File Handling Notes

**Important**: Due to the large file size and single-line format:
- Avoid opening in basic text editors (may freeze or crash)
- Use streaming JSON parsers for memory efficiency
- Consider converting to newline-delimited format for easier handling
- Git operations may be slower due to file size

## Related Data

The ASGS includes multiple levels of geographic areas:
- **SA1**: Smallest area (~400 people)
- **SA2**: Medium area (3,000-25,000 people)
- **SA3**: Regional area (30,000-130,000 people)
- **SA4**: Large area (100,000-300,000 people) - **This repository**
- **State/Territory**: Top-level divisions

## Future Additions

Potential additions to this repository could include:
- Other ASGS levels (SA1, SA2, SA3)
- Updated data from more recent ASGS releases (2016, 2021, 2026)
- Different geographic frameworks (Local Government Areas, postal areas)
- Additional attributes (names, codes, population data)
- Simplified versions for web visualization

## License & Attribution

When using ABS data, appropriate attribution to the Australian Bureau of Statistics should be included in derived works.

## Technical Notes

### Coordinate System
- The transform values indicate the data uses a projected coordinate system
- Scale and translate values are used to decode arc coordinates
- Final coordinates will be in the geographic coordinate system used by the ABS

### Data Integrity
- Large coordinate arrays encode precise boundaries
- The topological format ensures no gaps or overlaps between adjacent areas
- Shared boundaries between regions are encoded only once (space efficiency)

## Additional Resources

- [ABS Geography Information](https://www.abs.gov.au/geography)
- [ASGS Documentation](https://www.abs.gov.au/statistics/standards/australian-statistical-geography-standard-asgs)
- [TopoJSON Specification](https://github.com/topojson/topojson-specification)
