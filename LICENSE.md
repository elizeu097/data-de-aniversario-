# 1. Certifique-se que o nome aqui é 'dias' (com S no final)
anos = int(input("Anos: "))
meses = int(input("Meses: "))
dias = int(input("Dias: "))

# 2. Use o mesmo nome 'dias' aqui na conta
total_em_dias = (anos * 365) + (meses * 30) + dias

print(f"Total: {total_em_dias} dias")
