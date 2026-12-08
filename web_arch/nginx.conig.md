related `docker` configuration
###### docker image config
```dockerfile
FROM node:22-alpine

WORKDIR /app 

COPY package.json package-lock.json ./

RUN npm install

COPY . .

USER node

EXPOSE 3000

CMD [ "node", "server.js" ]
```

###### `docker-compose.yaml`
```dockerfile
services:
  app1:
    image: ashish4594/comments-app:latest
    container_name: comments-app1
    environment:
      - APP_NAME=App1
    ports:
      - "3001:3000"
    restart: unless-stopped
    networks:
      - comments-net  

  app2:
    image: ashish4594/comments-app:latest
    container_name: comments-app2
    environment:
      - APP_NAME=App2
    ports:
      - "3002:3000"
    restart: unless-stopped
    networks:
      - comments-net 

  app3:
    image: ashish4594/comments-app:latest
    container_name: comments-app3
    environment:
      - APP_NAME=App3
    ports:
      - "3003:3000"
    restart: unless-stopped
    networks:
      - comments-net
  
networks:
  comments-net:
    driver: bridge
```
### `engine-x(nginx)` bs shi
- ==Directives==: The actual instructions or commands that tell Nginx what to do eg: events, http.
- ==Contexts==: groups of related directive that apply to a certain part of configuration  
- nginx has one master process and several worker processes
- The main purpose of the master process is to read and evaluate configuration, and maintain worker processes. Worker processes do actual processing of requests.
- nginx employs event-based model and OS-dependent mechanisms to efficiently distribute requests among worker processes
- The number of worker processes is defined in the configuration file and may be fixed for a given configuration or automatically adjusted to the number of available CPU cores
- The way nginx and its modules work is determined in the configuration file. 
- By default, the configuration file is named `nginx.conf` and placed in the directory `/usr/local/nginx/conf`, `/etc/nginx`, or `/usr/local/etc/nginx`.
### Starting, Stopping, and Reloading Configuration
- Starting nginx `sudo systemctl start nginx`
  central command-line utility used to **manage `systemd`**. `systemd` is the standard initialization system and service manager for modern Linux operating systems
- Once nginx is started, it can be controlled by invoking the executable with the `-s` parameter. Use the following syntax: `nginx -s <signal>`
- Where _signal_ may be one of the following:
	- `stop` — fast shutdown
	- `quit` — graceful shutdown
	- `reload` — reloading the configuration file
	- `reopen` — reopening the log files'
- when the config file is changed, Nginx ignores the changes until you explicitly tell it to look at them. When you type `nginx -s reload` here is exactly what the Master Process does:
	- **The Safety Check:** It tests your new config file for typos or syntax errors.
	- **The Rollback:** If there is an error, the Master completely ignores your changes and keeps the server running with the old configuration
	- **The Handoff:** If the config is perfect, the Master creates _new_ Worker processes using the new rules.
	- **The Phase-Out:** The Master tells the _old_ Worker processes to stop accepting new visitors, finish serving their current visitors, and then self-destruct.
### `nginx.config` walkthrough
```ngnix.config
worker_processes 1;

events {
	worker_connections 1024;
}

http {
	upstream nodejs_cluster { 
	// here define all the servers where you need to serve the traffic
		least_conn;
		server 127.0.0.1:3001;
		server 127.0.0.1:3002 ;
		server 127.0.0.1:3003;
	}
	server {
		listen 8080; // put the port where we want to recive req
		server_name localhost;
		
		location / {
			proxy_pass http://nodejs_cluster; //define the upstream servers
			proxy_set_header Host $host; // passes to info about client
			proxy_set_header X-Real-IP $remote_addr; // passes the ip of client
		}
	}
}
```

###### `worker_processes`
- Controls how many parallel processes Nginx spawns to handle client requests
- Instead of using a new process for every incoming connection, Nginx uses worker processes that handle many connections using a single-threaded event loop
- *what dose the number represent ?*
	- The value is the number of worker processes Nginx should create
	- Each worker process runs independently and can handle its own set of connections
- This configuration directly influences how well it can handle traffic (performance)
- Should be tuned according to the server's hardware (CPU cores) and expected traffic load.
- `worker_processes auto` here, Nginx automatically detects the number of CPU cores available on  the server and starts a corresponding number of worker nodes
###### `events`
- **represents connection processing directives** that dictate how the server manages network connections and asynchronous I/O between clients and worker processes
- The `events` block usually contains a handful of vital configuration settings:
	- **`worker_connections`**: Defines the maximum number of simultaneous connections that a single worker process can open at once.
	- **`use`**: Specifies which event-processing method (connection-handling mechanism) Nginx should rely on.
	- **`multi_accept`**: A boolean flag telling Nginx whether a worker process should accept all new connections at once or take them one by one.
	- **`accept_mutex`**: Controls a load-balancing lock that determines how worker processes take turns accepting new connections.
###### `worker_connection`
- Per worker process: how many simultaneous connections can be opened

### Contexts
- A few top level directives, referred to as contexts, grouped together the directives that apply to different traffic types:
	- events - Genera connection processing
	- http - HTTP traffic
	- mail - Mail traffic
	- stream - TCP and UDP traffic
- Directives placed outside of these contexts are said to be in the main context.
##### `http`
- configuration specific to HTTP and affecting all virtual server
- this is where we define how to handle `http` req with nginx
###### `server`
- the server block is inside the http block
- Defines how Nginx should handle requests for a particular domain or IP address
- it dose things like, how to listen to connections, which domain or subdomain the configuration applies to, how to route the requests
- ==`listen:`== the IP and the port on which the server will accept the req.
- ==`server_name:`== Which domain or IP address this server block should respond to.
- ==`location: `==the root `( / )` URL, will apply to all request unless more specific location blocks are defined.
  what this dose is, when nginx accepts the req where to forward the req now -> to our express containers which we have created in the `docker-compose.yaml` file.
- ==`proxy_pass`==: Tells Nginx to "pass" the request to another server, making it act as a ==reverse proxy==.
- ==Upstream Block==: refers to servers that nginx forward request to, the upstream name is based on flow of date.
- ==Upstream Server==: refers to traffic going from a client to high level infra(application server).
- ==Downstream Server==: traffic(res) going back to client is downstream.
### some useful configurations
1. We want to forward info from the original client requests to the backend servers.
	- this helps backends servers get useful info bout the client and can also be used in logging or processing.
	- we can achive this by adding this inside the location directive,
	  `proxy_set_header Host $host`
	- `$host` it's  variable where nginx stores info about the client req  
  This is some of the meta date that we can also configure to send to the backend servers
![[Pasted image 20260901183137.png]]

- When Nginx acts as a reverse proxy, the requests coming to the backend servers originate from Nginx, not directly from the client as a result, backend servers would see the IP address of the Nginx server as the source of the request.
  
2. Want to forward the IP address of the client,
	- add this to location `proxy_set_header X—Real-IP $remote_addr;` 
	- the `$remote_addr` is the variable that stores the IP of the client.
	- this is important for logging, monitoring and security.
3. On more this, config is the mention of the file types from the res which we send from server
	- We need to tell Nginx to include the corresponding MIME types in the "content-type" response header, when sending a file
	- This helps the client understand how to process or render the file
	- can be done, by adding `include mine.types;` directive inside the http directive
4. How does Nginx decide to which server to forward the request to? configuring the load balancer logic for nginx
	- by default nginx will use round robin to forward req in a cyclic manner
	- we can overwrite this with the following configuration
	![[Pasted image 20260901184420.png]]
	- we can do this be adding the algo keyword in the place where we are defining the upstream connections;
		```json
		upstream nodejs_connections {
			least_conn; // here we define which algo to use for load disturbution.
			server 127.0.0.1:3001;
			server 127.0.0.1:3002;
			server 127.0.0.1:3003;
		}
		```

### configuring `https://` using nginx (secure SSL)
##### what is https
- HTTPS uses SSL to encrypt the data transmitted over the web
- All communication between the client and server is encrypted
- Even if someone intercepts the data, they cannot read it
##### what is SSL (Secure Sockets Layer) security
- it is a standard technology that keeps an internet connection safe by scrambling data sent between a website and a browser.
- It encrypts data into a secret code so hackers cannot read it during transfer.
- **Authentication**: It verifies that you are talking to the real website and not a fake copy
- **Data Integrity**: It checks that no one altered or tampered with the data while it was on the way
#### how to enable https
1. Obtain an SSL/TLS Certificate
	- SSL certificates enable encryption by using public-key cryptography
	- When a user connects to a website via HTTPs, the web server provides its SSL certificate, which contains a public key
	- the client browser uses this key to establish secure, encrypted session with the server
	- ==Generate a self-signed certificate==: Generated and signed by the server itself
	- ==CA-Signed Certificate==: Issued and authenticated by a trusted certificate authority
	  CA verifies the identity of the organization requesting the certificate
2. generating a self-signed certificate using `openssl`
	- open-source tool to generate keys, certificates and managing secure connections
```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout nginx-selfsigned.key -out nginx-selfsigned.crt
```
==Breakdown of the command==
- `openssl req`: initiates a certificate req generation process
- `x509`: Tells OpenSSL to output a certificate in this standard certificate format
- `-nodes`: Tells OpenSSL not to encrypt the private key with a passphrase
  stands for "No DES" (meaning no password encryption on the key).
- `-days 365`: Specifies validity period of the certificate, in this case 1 year
- `-newkey rsa:2048`: creates a 2048 bit RSA key pair
  RSA: most common public key encryption algorithm
- `-keyout nginx-selfsigned.key`: 
  Specifies the output file for the generated private key, in this case "`nginx-selfsigned.key`"
- `-out nginx-selfsigned.crt`:
  - Specifies the output file for the self-signed certificate, in this case "nginx-selfsigned.crt"
  - contains the certificate that holds the public key
- - **The `.key` (Private Key):** This is the server's deepest secret. It stays locked down on your Linux machine (usually with `chmod 600` permissions so only the `root` user can read it). It decrypts the traffic sent by the client.
- - **The `.crt` (Certificate/Public Key):** This is public information. When a user navigates to your HTTPS site, Nginx immediately hands this file to the user's browser. The browser uses it to encrypt the data before sending it to the server.

==changes for https req==
```bash
server {
    # Listen on port 443 and enable SSL
    listen 443 ssl;
    server_name yourdomain.com;

    # Point Nginx to the files you just generated
    ssl_certificate     /etc/nginx/ssl/nginx-selfsigned.crt;
    ssl_certificate_key /etc/nginx/ssl/nginx-selfsigned.key;

    location / {
        proxy_pass http://nodejs_cluster;
		proxy_set_header Host $host; 
		proxy_set_header X-Real-IP $remote_addr;
    }
}
```

#### redirecting `http` req to `https`
```ngnix
server {
    listen 443 ssl; // default 
    server_name ashishkr45.me;
    
    ssl_certificate     /etc/nginx/ssl/nginx-selfsigned.crt;
    ssl_certificate_key /etc/nginx/ssl/nginx-selfsigned.key;
    
    location / {
        proxy_pass http://nodejs_cluster;
		proxy_set_header Host $host; 
		proxy_set_header X-Real-IP $remote_addr;
    }
}

server {
	listen 80; // default port for http req
	server_name ashishkr45.me;
	
	location / {
		return 301 https://$host$request_uri;
	}
}
```