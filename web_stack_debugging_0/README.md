# Web Stack Debugging #0

## Task 0: Give Me a Page!

This project focuses on debugging an Apache web server running inside a Docker container.

### Objective

Fix Apache so that requesting the root page returns:

`Hello Holberton`

### Problem

The Docker container starts, but Apache is not serving the web page.

### Solution

Start the Apache service inside the container:

```bash
service apache2 start
```

### Testing

Run the following command from the host:

```bash
curl 0:8080
```

Expected output:

`Hello Holberton`

### Answer File

`0-give_me_a_page`

