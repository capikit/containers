# containers

A small client for the engine that runs containers on a machine: containers, images, networks and volumes. It speaks the Docker Engine API, without the libraries of Docker.

```go
c, err := containers.New("") // unix:///var/run/docker.sock, or tcp://host:2375

res, err := c.RunOnce(ctx, containers.ContainerSpec{Image: "alpine:3", Cmd: []string{"cat", "/in.txt"}},
	map[string][]byte{"in.txt": []byte("hello")})
// res.Stdout, res.Stderr, res.ExitCode
```

`NewGuarded` is for an address that a person chose: it goes out through [netguard](https://github.com/capikit/netguard).

This project is not made, endorsed or supported by Docker, Inc. Docker is a trademark of Docker, Inc.

[AGENTS.md](AGENTS.md) says how it is changed. The licence is [Apache-2.0](LICENSE).
