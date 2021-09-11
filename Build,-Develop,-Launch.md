# Clone
```
git clone --recursive git@github.com:The-Revolution-Network/BrightChain.git
```

# Build BrightChain Engine
```
cd BrightChain
dotnet build All.sln
```

# Build BrightChain Engine nuget
```
TODO
```

# Build BrightChain docker container
```
cd BrightChain/src/BrightChain.API
docker build -t brightchainapi:latest .
```

# Test
```
cd BrightChain
dotnet test All.sln
```

# Edit
Use Visual Studio 2022 (preview at this time) and open All.sln

# Launch container to production
First create a volume called brightchain-ssl and place the brightchain.pfx cert within it.
If already created, proceed:
```
docker run --rm -itd -v brightchain-ssl:/https:ro --privileged -p 80:80 -p 443:443 -e ASPNETCORE_URLS="https://+;http://+" -e ASPNETCORE_HTTPS_PORT=443 -e ASPNETCORE_Kestrel__Certificates__Default__Password="{YOUR PASSWORD}" -e ASPNETCORE_Kestrel__Certificates__Default__Path=/https/brightchain.pfx brightchainapi:splash
```