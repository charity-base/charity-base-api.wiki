* [Data] (#data)
* [API] (#api)
* [Website] (#website)
* [Analysis] (#analysis)

## Data

#### Schema
* Change `db.charities.charityNumber` field type to string. _**@drkane** - pull request submitted_
* De-construct `mainCharity` field object. **_dan-kwiat_**
* Rename `otherNames` -> `allNames`.
* Merge `objects`.
* Merge subsidiaries (`subNumber>0`) into main charities.
* Redefine `db.charities.areaOfOperation` field to reference `db.extract_aoo_ref` ids. **_dan-kwiat_**
* Redefine `db.charities.class` field to reference `db.extract_class_ref` ids. **_dan-kwiat_**
* Define new objectives / activities fields for charities to update directly.
* Timestamp each doc with last update (both from download & scraping)
* Address unknown field definitions in `partB` - [list here](https://gist.github.com/drkane/bae3fc8413e0075c7b7a496bb27ac3ee)
* Define practice for combining inconsistent data from multiple sources.
* Construct a definitive date registered and removed for each charity (NB this is more complicated than it looks)
* Better titlecase function ([example here in python](https://github.com/drkane/random-charity-bot/blob/master/fetch_charity_data.py#L21) - [tests](https://github.com/drkane/random-charity-bot/blob/master/test_fetch.py))

#### Countries
* Add Scottish register (separate collection & endpoint). **_@drkane_**
* Add NI register (separate collection & endpoint).
* Merge collections & endpoints.
* Add source, licence and acknowledgements to records

#### Geolocations
* Geocode registered address. **_dan-kwiat_**
* Geocode `extract_aoo_ref` - [list here](https://gist.github.com/drkane/8973fd75009f502f28aacfdc396b40d2) **_dan-kwiat_**
* Extract & geocode location entities from charity `activities` / `areasOfBenefit`?

#### Categories
* Categorise charities by size e.g. local/national/global (based on income and/or areas of operation?)
* Add tags that can be added by charities themselves

## API
* Introduce unit testing with Mocha + Chai
* Assign API keys for extended use
* Filter results by geolocation (proximity / bounding box)
* Allow charities to submit PUT requests to update their objectives / activities.

## Website
* Start new repo for charitybase.uk frontend. **_dan-kwiat_**
* Unique URL for each charity.
* Map view

## Analysis
* Plot trustee/employee/volunteer numbers. **_dan-kwiat_**
* Generate aggregate stats, eg for a local authority
