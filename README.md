# Rota Certa

App web para entregador de pacotes: importa a planilha do dia (.xlsx/.csv), agrupa os pacotes por rua, numera as paradas do menor para o maior número de casa e, na bipagem, lê o código de barras da etiqueta e mostra o número da parada em tamanho grande.

- Câmera ao vivo, foto da etiqueta ou digitação dos últimos números
- Sem planilha: bipa o pacote e o app lê o endereço da etiqueta (OCR) e completa a rua pelo CEP (ViaCEP)
- Pacote fora da planilha pode ser cadastrado na hora
- Mesmo endereço = mesmo número de parada
- Ordem das ruas ajustável (▲▼) e lembrada para os próximos dias
- Ordenação das ruas pelo mapa (OpenStreetMap)
- Botões para abrir cada parada no Waze ou Google Maps

A planilha fica só no aparelho (localStorage); nada é enviado para servidor.

Acesse: https://isabella-cavalcanti.github.io/rota-certa/
