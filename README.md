# logica-
# Generador básico de contraseñas seguras con validación

# Pedimos al usuario la longitud de la contraseña
longitud = int(input("Ingrese la longitud de la contraseña (mínimo 6): "))

# Definimos los caracteres disponibles
letras = string.ascii_letters   # Mayúsculas y minúsculas
numeros = string.digits         # 0-9
simbolos = string.punctuation   # Caracteres especiales

# Combinamos todos los caracteres
caracteres = letras + numeros + simbolos

# Validamos que la longitud mínima sea suficiente
if longitud < 6:
    print("La longitud mínima recomendada es 6.")
else:
    contrasena = ""

    # Aseguramos que la contraseña tenga al menos un tipo de cada carácter
    contrasena += random.choice(string.ascii_uppercase)  # Una mayúscula
    contrasena += random.choice(numeros)                 # Un número
    contrasena += random.choice(simbolos)                # Un símbolo

    # Ciclo repetitivo para completar el resto de la contraseña
    for i in range(longitud - 3):  # Restamos 3 porque ya agregamos 3 arriba
        contrasena += random.choice(caracteres)

    # Mezclamos los caracteres para que no siempre empiece igual
    contrasena = ''.join(random.sample(contrasena, len(contrasena)))

    # Mostramos la contraseña generada
    print("La contraseña generada es:", contrasena)
