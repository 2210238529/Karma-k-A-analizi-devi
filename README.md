1-InputFileNodes dosyasında ID sütunu düğüm isimleri olacak.
import pandas as pd

nodes_df = pd.read_csv("InputFileNodes.csv")

# ID sütunu düğüm ismi olacak
nodes_df.rename(columns={"id": "ID"}, inplace=True)
----------------------------------------------------------------------------

2-InputFileEdges dosyasında from ve to sütunları kenarları oluşturacak

edges_df = pd.read_csv("InputFileEdges.csv")
# Kenarları oluşturmak için sadece from → to kolonlarını alıyoruz
edges = list(zip(edges_df["from"], edges_df["to"]))
----------------------------------------------------------------------------
3-Tekrar eden kenarlar birleştirilecek
# from-to aynı olan tekrar kenarları birleştir (weight'leri topla)
edges_df = edges_df.groupby(["from", "to"], as_index=False).agg({"weight": "sum"})
----------------------------------------------------------------------------
4-Yönsüz Network oluşturulacak ve çizdilecek(network ismi G)
import networkx as nx
import matplotlib.pyplot as plt

# Yönsüz graph oluştur
G = nx.Graph()

# Kenarları grafa ekle
for _, row in edges_df.iterrows():
    G.add_edge(row["from"], row["to"], weight=row["weight"])

# Grafı çiz
plt.figure(figsize=(8, 6))
nx.draw(G, with_labels=True, node_size=500, font_size=8)
plt.show()
<img width="819" height="619" alt="download" src="https://github.com/user-attachments/assets/7fe654f7-042c-4957-861a-59d9d704e930" />
----------------------------------------------------------------------------------------------------------------------------------------
5-Yönlü Network oluşturulacak ve çizdilecek(network ismi G_directed)
# Yönlü graph oluştur
G_directed = nx.DiGraph()

# Kenarları ekle
for _, row in edges_df.iterrows():
    G_directed.add_edge(row["from"], row["to"], weight=row["weight"])

# Grafı çiz
plt.figure(figsize=(8, 6))
nx.draw(G_directed, with_labels=True, node_size=500, font_size=8, arrows=True)
plt.show()
<img width="819" height="619" alt="download" src="https://github.com/user-attachments/assets/a7ba64d1-9138-4c78-b601-9efd4e8c03cc" />
----------------------------------------------------------------------------------------------------------------------------------------
6-G network için tüm düğümlerin dereceleri listelenecek
# G yönsüz ağındaki tüm düğümlerin dereceleri
degrees = dict(G.degree())

print(degrees)
{'s01': 5, 's02': 5, 's03': 9, 's04': 7, 's15': 4, 's09': 4, 's10': 4, 's05': 5, 's08': 3, 's11': 3, 's12': 5, 's06': 5, 's17': 4, 's16': 2, 's07': 4, 's14': 4, 's13': 3}
----------------------------------------------------------------------------------------------------------------------------------------
7-G network için ortalama derece hesaplanacak
avg_degree = sum(dict(G.degree()).values()) / G.number_of_nodes()
print(avg_degree)
4.470588235294118
----------------------------------------------------------------------------------------------------------------------------------------
8-G network için histogram çizdirilecek
import matplotlib.pyplot as plt

degree_values = [d for n, d in G.degree()]

plt.hist(degree_values, bins=10)
plt.xlabel("Derece")
plt.ylabel("Frekans")
plt.title("G Network Derece Histogramı")
plt.show()
<img width="554" height="455" alt="download" src="https://github.com/user-attachments/assets/0108c332-1a20-4c8f-9188-3c0c6b31db7d" />
----------------------------------------------------------------------------------------------------------------------------------------
9-G network için her düğümün Degree centrality değerleri hesaplanacak
degree_centrality = nx.degree_centrality(G)
print(degree_centrality)
{'s01': 0.3125, 's02': 0.3125, 's03': 0.5625, 's04': 0.4375, 's15': 0.25, 's09': 0.25, 's10': 0.25, 's05': 0.3125, 's08': 0.1875, 's11': 0.1875, 's12': 0.3125, 's06': 0.3125, 's17': 0.25, 's16': 0.125, 's07': 0.25, 's14': 0.25, 's13': 0.1875}
----------------------------------------------------------------------------------------------------------------------------------------
10-G network için her düğümün Closeness centrality değerleri hesaplanacak
closeness_centrality = nx.closeness_centrality(G)
print(closeness_centrality)
{'s01': 0.5333333333333333, 's02': 0.48484848484848486, 's03': 0.6666666666666666, 's04': 0.6153846153846154, 's15': 0.48484848484848486, 's09': 0.41025641025641024, 's10': 0.47058823529411764, 's05': 0.5161290322580645, 's08': 0.45714285714285713, 's11': 0.5161290322580645, 's12': 0.5714285714285714, 's06': 0.5, 's17': 0.45714285714285713, 's16': 0.35555555555555557, 's07': 0.48484848484848486, 's14': 0.47058823529411764, 's13': 0.43243243243243246}
----------------------------------------------------------------------------------------------------------------------------------------
11- G network için her düğümün Betweenness centrality değerleri hesaplanacak
betweenness_centrality = nx.betweenness_centrality(G)
print(betweenness_centrality)
{'s01': 0.039146825396825395, 's02': 0.025992063492063486, 's03': 0.3404166666666666, 's04': 0.19566468253968256, 's15': 0.05621031746031746, 's09': 0.01736111111111111, 's10': 0.025843253968253963, 's05': 0.0654563492063492, 's08': 0.019593253968253965, 's11': 0.017916666666666664, 's12': 0.12271825396825395, 's06': 0.10018849206349206, 's17': 0.05293650793650794, 's16': 0.0, 's07': 0.050277777777777775, 's14': 0.04916666666666667, 's13': 0.02111111111111111}

----------------------------------------------------------------------------------------------------------------------------------------
12- G network için her düğümün Eigenvector centrality değerleri hesaplanacak
eigenvector_centrality = nx.eigenvector_centrality(G)
print(eigenvector_centrality)
{'s01': 0.3191408683729161, 's02': 0.2910340882293079, 's03': 0.4485472979675353, 's04': 0.3528334611736863, 's15': 0.23130251528184956, 's09': 0.1915922923064456, 's10': 0.22209545169996198, 's05': 0.2925525270528745, 's08': 0.16462950341222413, 's11': 0.1869275012952371, 's12': 0.24880953882933404, 's06': 0.20688820586442144, 's17': 0.14528213666865794, 's16': 0.06953859174549204, 's07': 0.1936188619934287, 's14': 0.14530038460965825, 's13': 0.1065065446362404}
----------------------------------------------------------------------------------------------------------------------------------------
13-G network için her düğümün Katz centrality değerleri hesaplanacak
katz_centrality = nx.katz_centrality_numpy(G, alpha=0.1, beta=1.0)
print(katz_centrality)
{'s01': 0.2661899546800005, 's02': 0.2585215019695379, 's03': 0.3478901457138072, 's04': 0.30380431183061046, 's15': 0.23327053927376878, 's09': 0.22137717853028713, 's10': 0.23134469275900305, 's05': 0.2586965789254257, 's08': 0.2054925425620492, 's11': 0.21263833994049872, 's12': 0.25655543309454776, 's06': 0.24429807821479615, 's17': 0.21748415830183043, 's16': 0.1721498705603482, 's07': 0.22594163228954287, 's14': 0.21497247277371395, 's13': 0.1948728533256948}
----------------------------------------------------------------------------------------------------------------------------------------
14-G network için her düğümün PageRank centrality değerleri hesaplanacak
pagerank = nx.pagerank(G, alpha=0.85)
print(pagerank)
{'s01': 0.08510275171090052, 's02': 0.07036723548249191, 's03': 0.07210878220106506, 's04': 0.07793068159840727, 's15': 0.05086993441701706, 's09': 0.055565198429846537, 's10': 0.05703894111148803, 's05': 0.04910224124242256, 's08': 0.05483671362647849, 's11': 0.030132480983098633, 's12': 0.05929092165421931, 's06': 0.06038211879945627, 's17': 0.05616702153345073, 's16': 0.05330205121583224, 's07': 0.0558770073826599, 's14': 0.05866910324143484, 's13': 0.05325681536973059}
----------------------------------------------------------------------------------------------------------------------------------------
15-G network için modularity hesaplanacak
import community.community_louvain as community_louvain
  # python-louvain paketi gerek

# Toplulukları (community) tespit et
partition = community_louvain.best_partition(G)

# Modularity hesapla
modularity = community_louvain.modularity(partition, G)
print(modularity)
0.6050925741390306
----------------------------------------------------------------------------------------------------------------------------------------
16- G network için density hesaplanacak
density = nx.density(G)
print(density)
0.27941176470588236
----------------------------------------------------------------------------------------------------------------------------------------
17- G network için average clustering hesaplanacak
avg_clustering = nx.average_clustering(G)
print(avg_clustering)
0.4205882352941176
----------------------------------------------------------------------------------------------------------------------------------------
18- G network için diameter hesaplanacak
if nx.is_connected(G):
    diameter = nx.diameter(G)
    print(diameter)
else:
    print("G grafı bağlı değil, diameter hesaplanamaz.")
4
----------------------------------------------------------------------------------------------------------------------------------------
19-G network için derece dağılımı hesaplanacak ve çizdirilecek 
import matplotlib.pyplot as plt

# Dereceler
degree_sequence = [d for n, d in G.degree()]

# Derece dağılımı
degree_count = {}
for d in degree_sequence:
    degree_count[d] = degree_count.get(d, 0) + 1

# Çizim
plt.bar(degree_count.keys(), degree_count.values())
plt.xlabel("Derece")
plt.ylabel("Düğüm Sayısı")
plt.title("G Network Derece Dağılımı")
plt.show()
<img width="554" height="455" alt="download" src="https://github.com/user-attachments/assets/a58b4e68-9063-4ece-9804-6790372332e7" />
----------------------------------------------------------------------------------------------------------------------------------------
20- Hesaplanan tüm metrikler yorumlanacak
print("=== G Ağ Metrikleri ===\n")

print(f"Toplam düğüm sayısı: {G.number_of_nodes()}")
print(f"Toplam kenar sayısı: {G.number_of_edges()}")
print(f"Ortalama derece: {avg_degree:.2f}")
print(f"Density (Yoğunluk): {density:.4f}")
print(f"Average Clustering (Ortalama Kümeleşme): {avg_clustering:.4f}")
if nx.is_connected(G):
    print(f"Diameter (Çap): {diameter}")
else:
    print("Diameter hesaplanamadı, graf bağlı değil.")
print(f"Modularity (Topluluk yapısı): {modularity:.4f}")

print("\n--- Merkeziyet Metrikleri ---")
print(f"Degree Centrality örnek: {list(degree_centrality.items())[:5]}")
print(f"Closeness Centrality örnek: {list(closeness_centrality.items())[:5]}")
print(f"Betweenness Centrality örnek: {list(betweenness_centrality.items())[:5]}")
print(f"Eigenvector Centrality örnek: {list(eigenvector_centrality.items())[:5]}")
print(f"Katz Centrality örnek: {list(katz_centrality.items())[:5]}")
print(f"PageRank örnek: {list(pagerank.items())[:5]}")

print("\n--- Yorum Önerileri ---")
print("""
- Yüksek Degree Centrality: Ağdaki en bağlantılı düğümler.
- Yüksek Closeness Centrality: Ağın diğer düğümlerine hızlı ulaşabilen düğümler.
- Yüksek Betweenness Centrality: Ağda köprü görevi gören düğümler.
- Yüksek Eigenvector / Katz / PageRank: Etkili ve merkezi düğümler.
- Density düşükse ağ seyrek, yüksekse ağ yoğun.
- Average Clustering yüksekse düğümler kendi aralarında sık bağlanmış.
- Modularity yüksekse ağ iyi tanımlanmış topluluklara sahip.
- Diameter büyükse ağ uzun yollar içeriyor.
""")


=== G Ağ Metrikleri ===

Toplam düğüm sayısı: 17
Toplam kenar sayısı: 38
Ortalama derece: 4.47
Density (Yoğunluk): 0.2794
Average Clustering (Ortalama Kümeleşme): 0.4206
Diameter (Çap): 4
Modularity (Topluluk yapısı): 0.6051

--- Merkeziyet Metrikleri ---
Degree Centrality örnek: [('s01', 0.3125), ('s02', 0.3125), ('s03', 0.5625), ('s04', 0.4375), ('s15', 0.25)]
Closeness Centrality örnek: [('s01', 0.5333333333333333), ('s02', 0.48484848484848486), ('s03', 0.6666666666666666), ('s04', 0.6153846153846154), ('s15', 0.48484848484848486)]
Betweenness Centrality örnek: [('s01', 0.039146825396825395), ('s02', 0.025992063492063486), ('s03', 0.3404166666666666), ('s04', 0.19566468253968256), ('s15', 0.05621031746031746)]
Eigenvector Centrality örnek: [('s01', 0.3191408683729161), ('s02', 0.2910340882293079), ('s03', 0.4485472979675353), ('s04', 0.3528334611736863), ('s15', 0.23130251528184956)]
Katz Centrality örnek: [('s01', 0.2661899546800005), ('s02', 0.2585215019695379), ('s03', 0.3478901457138072), ('s04', 0.30380431183061046), ('s15', 0.23327053927376878)]
PageRank örnek: [('s01', 0.08510275171090052), ('s02', 0.07036723548249191), ('s03', 0.07210878220106506), ('s04', 0.07793068159840727), ('s15', 0.05086993441701706)]

--- Yorum Önerileri ---

- Yüksek Degree Centrality: Ağdaki en bağlantılı düğümler.
- Yüksek Closeness Centrality: Ağın diğer düğümlerine hızlı ulaşabilen düğümler.
- Yüksek Betweenness Centrality: Ağda köprü görevi gören düğümler.
- Yüksek Eigenvector / Katz / PageRank: Etkili ve merkezi düğümler.
- Density düşükse ağ seyrek, yüksekse ağ yoğun.
- Average Clustering yüksekse düğümler kendi aralarında sık bağlanmış.
- Modularity yüksekse ağ iyi tanımlanmış topluluklara sahip.
- Diameter büyükse ağ uzun yollar içeriyor.

----------------------------------------------------------------------------------------------------------------------------------------
21-G network için  En Kritik 5 'Köprü' Düğümü sıralayınız
# Betweenness centrality zaten hesaplanmışsa
# En yüksek 5 düğümü bul
top5_bridges = sorted(betweenness_centrality.items(), key=lambda x: x[1], reverse=True)[:5]

print("En kritik 5 köprü düğümü (Betweenness Centrality’ye göre):")
for node, value in top5_bridges:
    print(f"{node}: {value:.4f}")
En kritik 5 köprü düğümü (Betweenness Centrality’ye göre):
s03: 0.3404
s04: 0.1957
s12: 0.1227
s06: 0.1002
s05: 0.0655
----------------------------------------------------------------------------------------------------------------------------------------
22- 21-G network için  En Kritik 5 'Lider ' Düğümü sıralayınız
# Degree centrality zaten hesaplanmışsa
# En yüksek 5 düğümü bul
top5_leaders = sorted(degree_centrality.items(), key=lambda x: x[1], reverse=True)[:5]

print("En kritik 5 lider düğüm (Degree Centrality’ye göre):")
for node, value in top5_leaders:
    print(f"{node}: {value:.4f}")
En kritik 5 lider düğüm (Degree Centrality’ye göre):
s03: 0.5625
s04: 0.4375
s01: 0.3125
s02: 0.3125
s05: 0.3125
----------------------------------------------------------------------------------------------------------------------------------------
23-G_directed network için derece dağılımı hesaplanacak ve çizdirilecek
import matplotlib.pyplot as plt

# Dereceler (in-degree ve out-degree ayrı ayrı)
in_degree_seq = [d for n, d in G_directed.in_degree()]
out_degree_seq = [d for n, d in G_directed.out_degree()]

# In-degree dağılımı
in_degree_count = {}
for d in in_degree_seq:
    in_degree_count[d] = in_degree_count.get(d, 0) + 1

plt.bar(in_degree_count.keys(), in_degree_count.values(), alpha=0.6, label="In-degree")

# Out-degree dağılımı
out_degree_count = {}
for d in out_degree_seq:
    out_degree_count[d] = out_degree_count.get(d, 0) + 1

plt.bar(out_degree_count.keys(), out_degree_count.values(), alpha=0.6, label="Out-degree")

plt.xlabel("Derece")
plt.ylabel("Düğüm Sayısı")
plt.title("G_directed Network Derece Dağılımı")
plt.legend()
plt.show()
<img width="554" height="455" alt="download" src="https://github.com/user-attachments/assets/08a1768b-62c7-4c11-83eb-16277ae2bfd9" />

----------------------------------------------------------------------------------------------------------------------------------------
24- G network için en güçlü 3 düğümü bularak ağdan kaldırınız ve oluşan yeni ağı çizdirerek değişimi yorumlayınız.
import matplotlib.pyplot as plt
import networkx as nx

# En güçlü 3 düğüm (degree centrality’ye göre)
top3_nodes = sorted(degree_centrality.items(), key=lambda x: x[1], reverse=True)[:3]
top3_nodes_names = [node for node, value in top3_nodes]

print("Ağdan kaldırılacak en güçlü 3 düğüm:", top3_nodes_names)

# Yeni graf oluştur (G kopyalanıyor)
G_new = G.copy()
G_new.remove_nodes_from(top3_nodes_names)

# Yeni ağı çiz
plt.figure(figsize=(8,6))
nx.draw(G_new, with_labels=True, node_size=500, font_size=8)
plt.title("G ağı (En güçlü 3 düğüm kaldırıldı)")
plt.show()

# Yorum önerisi:
"""
- Bu 3 düğüm kaldırıldığında ağın bağlantıları azalmış ve bazı düğümler izole olabilir.
- Networkün yoğunluğu düşer, diameter artabilir, clustering değişebilir.
- Bu yöntem ağ kırılganlığını ve kritik düğümlerin etkisini analiz etmek için kullanılır.
"""
 Ağdan kaldırılacak en güçlü 3 düğüm: ['s03', 's04', 's01']
<img width="819" height="642" alt="download" src="https://github.com/user-attachments/assets/9fbde694-3eb2-478f-8243-e31a636cc243" />

'\n- Bu 3 düğüm kaldırıldığında ağın bağlantıları azalmış ve bazı düğümler izole olabilir.\n- Networkün yoğunluğu düşer, diameter artabilir, clustering değişebilir.\n- Bu yöntem ağ kırılganlığını ve kritik düğümlerin etkisini analiz etmek için kullanılır.\n'

