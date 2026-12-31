# docker

A small client of the Docker Engine API: containers, images, networks and volumes, without the libraries of Docker.

```go
c, err := docker.New("") // unix:///var/run/docker.sock, or tcp://host:2375

res, err := c.RunOnce(ctx, docker.ContainerSpec{Image: "alpine:3", Cmd: []string{"cat", "/in.txt"}},
	map[string][]byte{"in.txt": []byte("hello")})
// res.Stdout, res.Stderr, res.ExitCode
```

`NewGuarded` is for an address that a person chose: it goes out through [netguard](https://github.com/capikit/netguard).

[AGENTS.md](AGENTS.md) says how it is changed. The licence is [Apache-2.0](LICENSE).
