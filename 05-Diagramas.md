## Diagrama de Clases
<img width="637" height="620" alt="image" src="https://github.com/user-attachments/assets/d3cae5b0-1fdb-4915-8c9d-b5f129059b0a" />

## Diagrama Entidad Relacion (DER)

<img width="741" height="403" alt="image" src="https://github.com/user-attachments/assets/0edf9cc3-ec6b-4b5e-ab34-ab2c296334d6" />

## Modelo Relacional

<img width="759" height="510" alt="image" src="https://github.com/user-attachments/assets/cc086f4e-0eac-4a82-a234-f8fc062a0c5b" />

## Esquema SQL para MySQL

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE roles (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL
);

CREATE TABLE user_roles (
    user_id INT,
    role_id INT,
    PRIMARY KEY (user_id, role_id),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (role_id) REFERENCES roles(id) ON DELETE CASCADE
);

## Uso en Python con mysql-connector-python

import mysql.connector

### Conexión a la base de datos
conexion = mysql.connector.connect(
    host="localhost",
    user="tu_usuario",
    password="tu_contraseña",
    database="tu_base_de_datos"
)

cursor = conexion.cursor()
### Crear tablas
cursor.execute("""
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
""")

cursor.execute("""
CREATE TABLE IF NOT EXISTS roles (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL
)
""")

cursor.execute("""
CREATE TABLE IF NOT EXISTS user_roles (
    user_id INT,
    role_id INT,
    PRIMARY KEY (user_id, role_id),
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    FOREIGN KEY (role_id) REFERENCES roles(id) ON DELETE CASCADE
)
""")

conexion.commit()
cursor.close()
conexion.close()

## Network repositorio de Github

<img width="1170" height="694" alt="image" src="https://github.com/user-attachments/assets/d7c6a52d-aa32-4d26-ad02-e78ce8178ea3" />
