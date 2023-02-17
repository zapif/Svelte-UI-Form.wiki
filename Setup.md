1. Create new directory to house backend and frontend
```
mkdir newDir
```
2. Run the Julia template file to create a new Julia package for the backend
```jl
using PkgTemplates

macro template()
    return :(Template(;
    user="zapif",
    dir=".",
    plugins = [!Git])
    )
end
print("Enter package name: ")
name = readline()
generate(name, @template)
mkdir(joinpath(name, "bin"))
touch(joinpath(name, "bin", "main.jl"))
```
3. Create the Svelte frontend
```
npm create vite@latest                
```
4. Create frontend using Svelte and once finished, build the project and copy it to the correct /var/www/html directory 
```
npm run build
sudo cp -rf dist/* /var/www/html/infobank/
```
5. Create the .conf file for the project and copy it to /etc/nginx/conf.d
```
server {
	listen 97;
	listen [::]:97;
	root /var/www/html/form;
	index index.html index.htm index.nginx-debian.html

	server_name svelte.com;

	location /api/create/ {
		proxy_pass http://localhost:8081;
	}
}
```
6. Create the backend using the Julia module created and start it by running the bin/main.jl file using ```julia bin/main.jl```
```jl
main.jl

using Backend

Backend.main()
```
7. Navigate to the localhost port specified in the conf file to see application