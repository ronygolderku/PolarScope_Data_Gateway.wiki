# Getting Started with PolarScope

PolarScope is a discovery catalogue for Antarctic and Southern Ocean data. It stores dataset descriptions and links to the organisations that host the files; it does not host the data itself.

## Find a dataset

Start with the question you are trying to answer. Note the region, time period, and measurement you need. For example:

> Sea-ice concentration in the Weddell Sea from 2015 to 2020.

In the application:

- Use `/search` for a keyword search such as `sea ice`, `chlorophyll`, or `temperature`.
- Use `/themes` to browse by research area.
- Use `/eo-missions` to browse by satellite mission.
- Use `/variables` to browse by measurement.

Search results can match product titles, descriptions, keywords, variables, and missions.

## Check the product details

Open a product record and check:

- **Coverage:** Does it include your region and time period?
- **Resolution:** Is the spatial and temporal detail suitable for the question?
- **Variables:** Does it contain the measurement you need?
- **Format:** Can your tools read NetCDF, HDF5, GeoTIFF, CSV, or another format?
- **Access:** Does the provider require registration or authentication?
- **Licence and citation:** Can you use the product, and how should it be cited?

Product titles can look similar. The coverage and provider documentation are usually the quickest way to distinguish them.

## Open the data provider

PolarScope links to the provider's page rather than serving the data directly. Read the provider documentation before downloading. It may explain:

- registration or account requirements;
- download and remote-access options such as HTTPS, FTP, OPeNDAP, or THREDDS;
- quality flags, processing levels, and known limitations; and
- licence and citation requirements.

Start with one file or a short time period. Confirm that you can open it and that the variables and coordinates are what you expect before downloading a larger collection.

## A small Python example

For a NetCDF file, `xarray` is a common starting point:

```python
import xarray as xr

dataset = xr.open_dataset("your_file.nc")
print(dataset)

# Select the Southern Ocean south of 40 degrees South.
southern_ocean = dataset.sel(lat=slice(-90, -40))
```

The exact variable names, coordinates, units, and longitude convention depend on the provider. Check the product documentation before analysing the values.

## Where to learn more

- In the application, open `/getting-started` for a short catalogue orientation.
- Open `/tutorials` for worked examples and notebooks.
- Open `/documentation` for formats, protocols, metadata, and terminology.
- Open `/metrics` to inspect catalogue coverage and product dates.

## Questions and issues

- [Report a bug or request a change](https://github.com/ronygolderku/PolarScope_Data_Gateway/issues)
- [Read the contributing guide](https://github.com/ronygolderku/PolarScope_Data_Gateway/blob/main/CONTRIBUTING.md)
- Email ACEAS.Project.Office@utas.edu.au for questions about the catalogue.

PolarScope is a discovery service. Always verify a dataset with its original provider before using it in research.
