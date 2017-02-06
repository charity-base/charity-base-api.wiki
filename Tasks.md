# Charity Base Tasks

- [Data] (#data)
- [API] (#api)
- [Website] (#website)
- [Analysis] (#analysis)
- [Contributors] (#contributors)

## Data

#### Schema
* Change `db.charities.charityNumber` field type to string.
* De-construct `mainCharity` field object. [dan-kwiat] (#dan-kwiat)
* Rename `otherNames` -> `allNames`.
* Merge `objects`.
* Merge subsidiaries (`subNumber>0`) into main charities.
* Redefine `db.charities.areaOfOperation` field to reference `db.extract_aoo_ref` ids. [dan-kwiat] (#dan-kwiat)
* Redefine `db.charities.class` field to reference `db.extract_class_ref` ids. [dan-kwiat] (#dan-kwiat)
* Define new objectives / activities fields for charities to update directly.
* Timestamp each doc with last update (both from download & scraping)
* Address unknown field definitions in `partB`.
* Define practice for combining inconsistent data from multiple sources.

#### Countries
* Add Scottish register (separate collection & endpoint).
* Add NI register (separate collection & endpoint).
* Merge collections & endpoints.

#### Geolocations
* Geocode registered address. [dan-kwiat] (#dan-kwiat)
* Geocode `extract_aoo_ref`. [dan-kwiat] (#dan-kwiat)
* Extract & geocode location entities from charity `activities` / `areasOfBenefit`?

#### Categories
* Categorise charities by size e.g. local/national/global (based on income and/or areas of operation?)

## API
* Assign API keys for extended use
* Filter results by geolocation (proximity / bounding box)
* Allow charities to submit PUT requests to update their objectives / activities.

## Website
* Start new repo for charitybase.uk frontend. [dan-kwiat] (#dan-kwiat)
* Unique URL for each charity.
* Map view

## Analysis
* Plot trustee/employee/volunteer numbers. [dan-kwiat] (#dan-kwiat)
