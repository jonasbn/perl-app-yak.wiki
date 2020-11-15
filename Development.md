# Notes

## How do I calculate a checksum?

```bash
$ shasum --algorithm 256 CONTRIBUTING.md
827672d20e63f888a47e05bb6f598b21600f2f0a497cdff05609fc47274c4f4a  CONTRIBUTING.md
```

`shasum` comes from [Digest::SHA](https://metacpan.org/release/Digest-SHA) [more details](https://metacpan.org/pod/distribution/Digest-SHA/shasum)

## Build in Docker

`docker build -t jonasbn/yak .`

## Run in Docker

`docker run --rm -it -v $PWD:/tmp jonasbn/yak`