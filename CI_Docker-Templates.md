
# CI - Docker Templates

## administrative

## building

```shell
docker build templates/ttcards -t ttcards:0.13.1 # --push
docker build templates/docs -t ttcards:0.13.1 # --push
```

## one-off run
```shell
docker run --rm -it \
    -v ~/Projects/nomlib.git/third-party:/ttcards/third-party \
    ttcards:0.13.1
```

