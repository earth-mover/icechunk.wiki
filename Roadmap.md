## Roadmap to Icechunk 1.0
### Features
* Commit conflict detection, resolution and rebase
* Current session status (`git status`)
* Support GCP
* Distributed write support with `dask.array`
* Credential sets for virtual datasets
* Complete Python API
* Better documentation and examples


### Performance
* Create scale benchmark of daily updated dataset (15M chunks)
* Create performance benchmark for read and write, compare to Zarr 3 + fsspec/s3
* Optimize if needed based on benchmarks: manifest splitting, history splitting, attribute files.
* Optimize virtual dataset prefixes
* Improve `list_dir` performance (which will improve other functions)
* Improve performance of `get_size`

### Refactoring
* Better Python API

### Correctness
* Ingest native datasets: `hrrr`, `gfs`, sentinel data cube
* Ingest virtual datasets: `arco-era5`, `lens`, `cmip6`
* Add property and stateful tests from Zarr 3 and Arraylake
* Document and exercise on-disk versioning

## Roadmap beyond Icechunk 1.0
### Features
* Persistent configuration
* More powerful conflict detection and resolution
* Better error messages
* Version expiration, garbage collection
* Chunk level statistics
* Variable length chunks

### Performance
* Chunk compaction
* Request batching and splitting
* Manifest compression and serialization improvements
* Manifest split heuristics
* Bringing parts of the codec pipeline to the Rust side
* Better caching, in memory and optionally on local disk
