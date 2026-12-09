# Dá pra ir de moto?

App web (PWA) que dá uma nota de 0 a 100 para andar de moto num lugar ou num trajeto (ida e volta), avaliando cada trecho no horário em que você passa por ele.

Fontes públicas e gratuitas, consultadas direto do navegador:
- Open-Meteo: 10 modelos (ECMWF IFS e AIFS, GFS, ICON, GEM, JMA, Météo-France, UKMO, CMA, BOM) e conjuntos ECMWF/GFS/ICON/GEM
- CPTEC/INPE via BrasilAPI: previsão da cidade
- METAR dos aeroportos via Iowa Environmental Mesonet
- INMET: avisos meteorológicos por município
- RainViewer: radar das últimas 2 h
- NASA GIBS: satélite GOES-East infravermelho
- OSRM (OpenStreetMap): rota entre municípios de SP (645 cidades do IBGE embutidas)
- Avisos INMET cruzados com o polígono de cada aviso

Sem servidor, sem chave de API. Publicado com GitHub Pages.

## Subpágina: Missão Imóvel em Dia

Em `/imovel/`: diagnóstico gratuito e gamificado para problemas de documentação e regularização de imóveis (contrato de gaveta, inventário, construção sem aprovação, multa da prefeitura etc.). Página estática, sem servidor; o progresso fica salvo no navegador.
