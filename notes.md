# Errors:

### Error 1 (solved)

When running `dts code start_matrix`


An error occurred while running the engine. The error reads:
409 Client Error for http+docker://localhost/v1.51/containers/create?name=dts-matrix-engine: Conflict ("Conflict. The container name "/dts-matrix-engine" is already in use by container "68fe32e3ff56fccf26a25351062d7db4d709169e88cc56986afa784b0ba8e35c". You have to remove (or rename) that container to be able to reuse that name.")

The Engine failed to become healthy within 20 seconds. Try running with the --verbose flag to gain insights into the problem.
The error reads:
Run the engine first.

solved with `docker rm "68fe32e3ff56fccf26a25351062d7db4d709169e88cc56986afa784b0ba8e35c"`


### Error 2 - (unsolved)

`odometry.rviz` has no Image



## Commands

```
> dts duckiebot virtual start bobbyvirt
> dts code start_matrix
> dts code editor
> dts code build -R bobbyvirt


# testing
> dts code workbench -m -R bobbyvirt 
> dts code vnc -R bobbyvirt
```

## Final results

For virtual bot:
```
> dts duckiebot virtual start bobbyvirt
> dts code start_matrix


> dts code build -R bobbyvirt
> dts duckiebot keyboard_control bobbyvirt
> dts code workbench -m -R bobbyvirt 
> code: quackquack
> dts code vnc -R bobbyvirt
```

For physical duckiebot:


