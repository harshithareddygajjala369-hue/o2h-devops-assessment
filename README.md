 Troubleshooting Scenarios

 Scenario 1: Docker Container Exits Immediately After Startup

If a Docker container stops immediately after starting, the first thing I would check is whether the application inside the container is running correctly. This can happen if the application crashes during startup, required dependencies are missing, or the command specified in the Dockerfile is incorrect. Another possible reason is a port conflict or configuration issue.

To troubleshoot the problem, I would examine the container logs and inspect its details using the following commands:

```bash
docker logs <container-id>
docker ps -a
docker inspect <container-id>
```

These commands help identify the exact reason why the container stopped.
 Scenario 2: Application Works Locally but Not on the Server

If the application runs correctly on my local machine but fails on the server, I would first verify the server configuration. I would check whether the required ports are open, firewall rules are configured correctly, and all necessary environment variables are available. I would also ensure that the Docker service and network settings are functioning properly.

To identify the issue, I would use the following commands:

```bash
docker logs <container-id>
ping <server-ip>
curl http://localhost:3000
netstat -ano
```

These checks help determine whether the problem is related to networking, server configuration, or application deployment.

```
```
