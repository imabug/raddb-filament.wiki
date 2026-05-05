# Database schema

The RadDB database consists of the following tables:

## Laravel tables
These are tables created with Laravel's default migraitons.
* users
* cache
* jobs

## Lookup tables
The lookup tables contain relatively fixed information used by other tables.
* facilities
* locations
* modalities
* manufacturers
* testtypes

### Facilities table
A facility is intended to be an organizationally distinct entity, such as a hospital, medical center, clinic, etc.

### Locations table
A location is intended to be an organizational unit within a facility, such as a Radiology department.

### Modalities table
List of imaging modalities that machines will be associated with, such as Radiography, Fluoroscopy, CT, etc.

### Manufacturers table
List of equipment manufacturers

### Testtypes table
List of test types, such as routine equipment test, acceptance, etc.

## Main tables
* machines
* testdates
* testedby
* opnotes
* tubes

## Views
* lastyear_view
* thisyear_view
* surveyschedule_view

## Spatie Laravel Medialibrary
* media

# Models
## Lookup tables

# Filament PHP Panels