# Parcial_4_B_Matias_Zenteno
def mostrar_menu():

  print("\n========== MENÚ PRINCIPAL ==========")

  print("1. Agregar tarea")

  print("2. Buscar tarea")

  print("3. Eliminar tarea")

  print("4. Actualizar estado")

  print("5. Mostrar tareas")

  print("6. Salir")

  print("====================================")



def solicitar_opcion():

  while True:

    try:

      opcion = int(input("Seleccione una opción: "))

      return opcion

    except ValueError:

      print("Error: Por favor, ingrese un número entero válido.")




def validar_descripcion(descripcion):

  return len(descripcion.strip()) > 0



def validar_prioridad(prioridad_str):

  try:

    prioridad = int(prioridad_str)

    return 1 <= prioridad <= 10

  except ValueError:

    return False



def validar_tiempo(tiempo_str):

  try:

    tiempo = float(tiempo_str)

    return tiempo > 0

  except ValueError:

    return False





def agregar_tarea(lista_tareas):

  print("\n--- Agregar Nueva Tarea ---")

  descripcion = input("Ingrese la descripción de la tarea: ")

  prioridad_str = input("Ingrese la prioridad (número entero entre 1 y 10): ")

  tiempo_str = input("Ingrese el tiempo estimado en horas (mayor que cero): ")

   

  valido = True

   

  if not validar_descripcion(descripcion):

    print("Error: La descripción no puede estar vacía ni contener solo espacios en blanco.")

    valido = False

     

  if not validar_prioridad(prioridad_str):

    print("Error: La prioridad debe ser un número entero entre 1 y 10.")

    valido = False

     

  if not validar_tiempo(tiempo_str):

    print("Error: El tiempo estimado debe ser un número decimal mayor que cero.")

    valido = False

     

  if valido:

    nueva_tarea = {

      "descripcion": descripcion.strip(),

      "prioridad": int(prioridad_str),

      "tiempo_estimado": float(tiempo_str),

      "completada": False 

    }

    lista_tareas.append(nueva_tarea)

    print("¡Tarea agregada con éxito!")

  else:

    print("No se pudo registrar la tarea debido a errores en los datos ingresados.")





def buscar_tarea(lista_tareas, descripcion_buscar):

  for i, tarea in enumerate(lista_tareas):

    if tarea["descripcion"].lower() == descripcion_buscar.strip().lower():

      return i

  return -1





def actualizar_estado(lista_tareas):

  for tarea in lista_tareas:

    if tarea["prioridad"] >= 5:

      tarea["completada"] = True

    else:

      tarea["completada"] = False






def mostrar_tareas(lista_tareas):


  actualizar_estado(lista_tareas)

   

  print("\n=== LISTA DE TAREAS ===")

  if not lista_tareas:

    print("No hay tareas registradas en el sistema.")

    return

     

  for tarea in lista_tareas:

    estado = "COMPLETADA" if tarea["completada"] else "PENDIENTE"

    print(f"Descripción: {tarea['descripcion']}")

    print(f"Prioridad: {tarea['prioridad']}")

    print(f"Tiempo estimado: {tarea['tiempo_estimado']:.1f}")

    print(f"Estado: {estado}")

    print("*********************************")






def main():

  lista_tareas = []

   

  while True:

    mostrar_menu()

    opcion = solicitar_opcion()

     

    if opcion == 1:

      agregar_tarea(lista_tareas)

       

    elif opcion == 2:

      print("\n--- Buscar Tarea ---")

      desc_buscar = input("Ingrese la descripción de la tarea a buscar: ")

      idx = buscar_tarea(lista_tareas, desc_buscar)

      if idx != -1:

        tarea = lista_tareas[idx]

        estado = "COMPLETADA" if tarea["completada"] else "PENDIENTE"

        print(f"\nTarea encontrada en la posición {idx}:")

        print(f"Descripción: {tarea['descripcion']}")

        print(f"Prioridad: {tarea['prioridad']}")

        print(f"Tiempo estimado: {tarea['tiempo_estimado']:.1f}")

        print(f"Estado: {estado}")

      else:

        print("Tarea no encontrada.")

         

    elif opcion == 3:

      print("\n--- Eliminar Tarea ---")

      desc_eliminar = input("Ingrese la descripción de la tarea a eliminar: ")

      idx = buscar_tarea(lista_tareas, desc_eliminar)

      if idx != -1:

        lista_tareas.pop(idx)

        print("¡Tarea eliminada con éxito!")

      else:

        print(f"La tarea '{desc_eliminar}' no se encuentra registrada.")

         

    elif opcion == 4:

      actualizar_estado(lista_tareas)

      print("\nEstados actualizados correctamente según el nivel de prioridad.")

       

    elif opcion == 5:

      mostrar_tareas(lista_tareas)

       

    elif opcion == 6:

      print("\nSaliendo del programa... ¡Hasta luego!")

      break

    else:

      print("Opción inválida. Intente de nuevo.")



if __name__ == "__main__":

  main()
