#LOTES DISPONIBLES

# Matriz de lotes
lotes_disponibles = [[f"({i+1},{j+1})" for j in range(5)] for i in range(4)]
lotes_vendidos = [[False] * 5 for _ in range(4)]

# Lista de detalles de lotes seleccionados
lotes_seleccionados = []

def mostrar_menu():
    print("------ Menú ------")
    print("[1] Ver disponibilidad de lotes")
    print("[2] Seleccionar un lote")
    print("[3] Ver detalles del lote seleccionado")
    print("[4] Ver Clientes")
    print("[5] Salir")

def mostrar_lotes():
    print("Lotes Disponibles:")
    for i in range(4):
        for j in range(5):
            if lotes_vendidos[i][j]:
                print("[X]", end=" ")
            else:
                print(lotes_disponibles[i][j], end=" ")
        print()

def seleccionar_lote():
    mostrar_lotes()
    fila = int(input("Ingrese el número de fila: "))
    columna = int(input("Ingrese el número de columna: "))

    if fila < 1 or fila > 4 or columna < 1 or columna > 5:
        print("Coordenadas inválidas. Por favor, ingrese nuevamente.")
        return

    if lotes_vendidos[fila - 1][columna - 1]:
        print("El lote seleccionado no está disponible.")
    else:
        rut = input("Ingrese su RUT: ")
        nombre = input("Ingrese su nombre completo: ")
        telefono = input("Ingrese su teléfono: ")
        email = input("Ingrese su email: ")

        lote_seleccionado = {
            "fila": fila,
            "columna": columna,
            "RUT": rut,
            "nombre": nombre,
            "teléfono": telefono,
            "email": email
        }
        lotes_seleccionados.append(lote_seleccionado)
        lotes_vendidos[fila - 1][columna - 1] = True
        print("Lote seleccionado exitosamente.")

def ver_detalles_lote():
    if len(lotes_seleccionados) == 0:
        print("No ha seleccionado ningún lote.")
    else:
        indice = int(input("Ingrese el número de lote seleccionado: "))

        if indice < 0 or indice >= len(lotes_seleccionados):
            print("Número de lote inválido.")
        else:
            lote = lotes_seleccionados[indice]
            print("Detalles del lote seleccionado:")
            print("Número de lote:", indice)
            print("Fila:", lote["fila"])
            print("Columna:", lote["columna"])
            print("RUT:", lote["RUT"])
            print("Nombre:", lote["nombre"])
            print("Teléfono:", lote["teléfono"])
            print("Email:", lote["email"])

def ver_clientes():
    if len(lotes_seleccionados) == 0:
        print("No hay clientes registrados.")
    else:
        print("Clientes:")
        for indice, lote in enumerate(lotes_seleccionados):
            print("Número de lote:", indice)
            print("RUT:", lote["RUT"])
            print("Nombre:", lote["nombre"])
            print("Teléfono:", lote["teléfono"])
            print("Email:", lote["email"])
            print()

def main():
    while True:
        mostrar_menu()
        opcion = input("Ingrese su opción: ")

        if opcion == "1":
            mostrar_lotes()
        elif opcion == "2":
            seleccionar_lote()
        elif opcion == "3":
            ver_detalles_lote()
        elif opcion == "4":
            ver_clientes()
        elif opcion == "5":
            print("Gracias por utilizar el sistema. ¡Hasta luego!")
            break
        else:
            print("Opción inválida. Por favor, ingrese nuevamente.")

if _name_ == "_main_":
    main()
