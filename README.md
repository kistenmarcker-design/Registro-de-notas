# Registro-de-notas
Programa para registrar notas de uma turma e calcular a média.
notas = []  # lista para armazenar as notas

print("Digite as notas dos alunos (de 0 a 10).")
print("Quando terminar, digite 'fim'.\n")

while True:
    entrada = input("Digite uma nota ou 'fim' para encerrar: ")

    # Verifica se o usuário deseja encerrar
    if entrada.lower() == 'fim':
        break

    try:
        nota = float(entrada)

        # Verifica se a nota é válida
        if 0 <= nota <= 10:
            notas.append(nota)
        else:
            print("⚠️ Nota inválida! Digite um valor entre 0 e 10.")
    except ValueError:
        print("⚠️ Entrada inválida! Digite um número válido ou 'fim' para encerrar.")

# Exibe o resultado
if len(notas) > 0:
    media = sum(notas) / len(notas)
    print(f"\nForam registradas {len(notas)} notas.")
    print(f"Média da turma: {media:.2f}")
else:
    print("\nNenhuma nota válida foi registrada.")
