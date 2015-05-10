




















CLASS KE 1
Metod void enskapsulasi()
	Deklarasikan variable dan jangan lupa private
	Gunakan enkapsulasi pada variablelnya menggunakan set get

CLASS KE 2
Metod void identitas ()
Tampilkanmasukkannamaruangan :
Scanner setNamaRuangan
Tampilkanmasukkanlokasirunagan :
ScannersetLokasiRuang
Tampilkanpilih program fakultas :
ScannersetProgramFakultas
String input (
)
	Tampilkanmasukkanpanjangruang :
Scanner set panjang	
	Tampilkanmasukkanlebarruang :
	Scanner set lebar
Tampilkanmasukkanjumlahkursi :
	Scanner  jumlahkursi
Tampilkanmasukkanjumlahpintu :
	Scanner jumlahpintu
Tampilkanmasukkanjumlahjendela :
Scanner jumlahjendela
Masukanjumlahsteker
Scannner set jumlahsteker
Masukankondisisteker
Scanner set kondisisteker
Masukanposisisteker
Scanner set posisisteker
Masukanjumlahkabel LCD
Scanner set jumlahkabel
Masukankondisikabel
Scanner set kondisikabel
Masukanposisikabel
Scanner set posisikabel
Masukanjumlahdankondisilampu
Scanner set jumlahkondisilampu
Masukanposisilampu
Scanner set posisilampu
Masukanjumlahdankondisikipasangin
Scanner set jumlahkondisikipasangin
Masukanposisikipasangin
Scanner Set kipasangin
Masukanjumlahdankondisi AC
Scanner set jumlahkondisiAC
Masukanposisi AC
Scanner set posisiAC
Pilih SSID
Scanner set SSID
Masukan bandwidth
Scanner set bandwidth
Masukanjumlahkondisi CCTV
Scanner set jumlahkondisi CCTV
Menginputkankondisilantai
Menginputkankondisidinding
Menginputkankondisiatap
Menginputkankondisipintu
Menginputkankondisijendela
Inputandari user tentangsirkulasiudara
	Inputandari user tentangpencahayaan
	Inputandari user tentangkelembapan(%)
	Inputandari user tentangsuhu (Celcius)
	Set kebisingan
Set bau
Set kebocoran
Set kerusakan
Set keausan

Metodhitungluas()
Luas =Getpanjang*getluas
Metodbentukruang()
	If(getpanjang==getlebar)
	TidakSesuai
	Else
	sesuai
Metodrasioluas()
	Hasil = luas/getjumlahkursi
	If(hasil>=0.5)
	Tampilkansesuai
	Else
	TampilkanTidaksesuai
Metodanalisispintu  ()
	If(getpintu>=2&&getjendela>=1)
	Tampilkansesuai
	Else
tidaksesuai
Method posisi sarana
Analisiskelistrikan ()
	If (steker>= 4 )
		Sesuaiataulayak
	Else 
		Tidaksesuaiatautidaklayak
	End if
		If (posisi = di pojokruang&&posisi = dekatdosen)
			Sesuaiataulayak
		Else
			Tidaklayakatautidaksesuai
		End if
		End method
AnalisisLCD()
	If (kabel LCD >= 1&&kabel LCD berfungsi)
		Sesuaiataulayak
	Else 
		Tidaksesuaiatautidaklayak
	End if
	If (posisi = dekatdosen)
		Sesuai
	Else
		Tidaksesuai
	End if
	End method
Analisislampu()
	If (jumlahlampu>= 18)
		Sesuai
	Else
		Tidaksesuai
	End if
	If (posisi = atapruangan)
		Sesuai
	Else
		Tidaksesuai
	End if
	End method
Analisiskipasangin()
	If (jumlahkipasangin>=2 &&kondisi>=2)
		Sesuai
	Else
		Tidaksesuai
	End if
	End method
Analisis AC ()
	If (jumlah AC >=1 &&kondisibaik>=1)
		Sesuai
	Else
		Tidaksesuai
	End if 
	If (posisidibelakangataudisamping)
		Sesuai
		Else 
			Tidaksesuai
		End if
		End method
Analisisinternet()
	If (SSID = UMM Hotspot &&bisa login)
		Sesuai
	Else
		Tidaksesuai
	End if
	End method
Analisisi CCTV ()
	If (CCTV =2 && CCTV baik =2)
		sesuai
	Else
		Tidaksesuai
	End if
	End method
If (method analisiskelistrikan&& method analisis LCD && method analisislampu&& method analisiskipasangin&& method analisisAC  && method analisis internet &&analisis CCTV)
	sesuai
Else
	Tidaksesuai
End if
End method
String Lingkungan();
Menganalisiskondisi
if ( kondisi == bersih) 
makasesuai
Else tidaksesuai

End else
End Method
Method void kebersihan ()

	

MethodSirkulasiudara()
	If ( sirkulasi == lancar )
		Tampilkansesuai
	Else 
		Tampilantidaksesuai
Methodpencahayaan()
	If( 250 >= cahaya<=350 )
		Tampilkansesuai
	Else 
		Tampilkantidaksesuai
Methodkelembapan()
	If( 70 >= lembab<= 80 )
		Tampilkansesuai
	Else 
		TampilkanTidaksesuai
Methodsuhu ()
	If( 25 >= lembab<=35 )
		Tampilkansesuai
	Else 
		Tampilkantidaksesuai
End 
Metod void kenyamanan;
input

Metod void analisiskebisingan()
	If(kondisi=tidakbising)
		Makasesuai
	Else 	
		Tidaksesuai

Metod void analisisbau()
	If(kondisi=tidakbau)
		Makasesuai
	Else 	
		Tidaksesuai

Metodvoid analisiskebocoran()
	If(kondisi=tidakbocor)
		Makasesuai
	Else 	
		Tidaksesuai

Metodvoid analisiskerusakan()
	If(kondisi=tidakrusak)
		Makasesuai
	Else 	
		Tidaksesuai
Metodkeamananruang()
Metodvoidanalisiskeausan()
	If(kondisi=tidakrusak)
		Makasesuai
	Else 	
		Tidaksesuai
Metodkekokohan()
	If  kekokohahsamadenganyatampikansesuai
Else tampilkantidaksesuai
MetodanalisisPJ()
If  getjendelaada==sesuai
 Else taksesuai
Metodanaliskeamanan()
If analysis keamanan = amanmakasesuai
Else tidaksesuai	

Class 3
RuangDosen
RuangDosen di extends dari Class Ruang
RuangDosen() {
       Input nama ruang
        Set Ruang
        Input lokasi ruang
     Set lokasi ruang 
    }
@override
Metod void identitas ()
Tampilkanmasukkannamaruangan :
Scanner setNamaRuangan
Tampilkanmasukkanlokasirunagan :
ScannersetLokasiRuang
Tampilkanpilih program fakultas :
ScannersetProgramFakultas
String input (
)
	Tampilkanmasukkanpanjangruang :
Scanner set panjang	
	Tampilkanmasukkanlebarruang :
	Scanner set lebar
Tampilkanmasukkanjumlahkursi :
	Scanner  jumlahkursi
Tampilkanmasukkanjumlahpintu :
	Scanner jumlahpintu
Tampilkanmasukkanjumlahjendela :
Scanner jumlahjendela
Masukanjumlahsteker
Scannner set jumlahsteker
Masukankondisisteker
Scanner set kondisisteker
Masukanposisisteker
Scanner set posisisteker
Masukanjumlahkabel LCD
Scanner set jumlahkabel
Masukankondisikabel
Scanner set kondisikabel
Masukanposisikabel
Scanner set posisikabel
Masukanjumlahdankondisilampu
Scanner set jumlahkondisilampu
Masukanposisilampu
Scanner set posisilampu
Masukanjumlahdankondisikipasangin
Scanner set jumlahkondisikipasangin
Masukanposisikipasangin
Scanner Set kipasangin
Masukanjumlahdankondisi AC
Scanner set jumlahkondisiAC
Masukanposisi AC
Scanner set posisiAC
Pilih SSID
Scanner set SSID
Masukan bandwidth
Scanner set bandwidth
Masukanjumlahkondisi CCTV
Scanner set jumlahkondisi CCTV
Menginputkankondisilantai
Menginputkankondisidinding
Menginputkankondisiatap
Menginputkankondisipintu
Menginputkankondisijendela
Inputandari user tentangsirkulasiudara
	Inputandari user tentangpencahayaan
	Inputandari user tentangkelembapan(%)
	Inputandari user tentangsuhu (Celcius)
	Set kebisingan
Set bau
Set kebocoran
Set kerusakan
Set keausan

Metodhitungluas()
Luas =Getpanjang*getluas
Metodbentukruang()
	If(getpanjang==getlebar)
	TidakSesuai
	Else
	sesuai
Metodrasioluas()
	Hasil = luas/getjumlahkursi
	If(hasil>=0.5)
	Tampilkansesuai
	Else
	TampilkanTidaksesuai
Metodanalisispintu  ()
	If(getpintu>=2&&getjendela>=1)
	Tampilkansesuai
	Else
tidaksesuai
Method posisi sarana
Analisiskelistrikan ()
	If (steker>= 4 )
		Sesuaiataulayak
	Else 
		Tidaksesuaiatautidaklayak
	End if
		If (posisi = di pojokruang&&posisi = dekatdosen)
			Sesuaiataulayak
		Else
			Tidaklayakatautidaksesuai
		End if
		End method
AnalisisLCD()
	If (kabel LCD >= 1&&kabel LCD berfungsi)
		Sesuaiataulayak
	Else 
		Tidaksesuaiatautidaklayak
	End if
	If (posisi = dekatdosen)
		Sesuai
	Else
		Tidaksesuai
	End if
	End method
Analisislampu()
	If (jumlahlampu>= 18)
		Sesuai
	Else
		Tidaksesuai
	End if
	If (posisi = atapruangan)
		Sesuai
	Else
		Tidaksesuai
	End if
	End method
Analisiskipasangin()
	If (jumlahkipasangin>=2 &&kondisi>=2)
		Sesuai
	Else
		Tidaksesuai
	End if
	End method
Analisis AC ()
	If (jumlah AC >=1 &&kondisibaik>=1)
		Sesuai
	Else
		Tidaksesuai
	End if 
	If (posisidibelakangataudisamping)
		Sesuai
		Else 
			Tidaksesuai
		End if
		End method
Analisisinternet()
	If (SSID = UMM Hotspot &&bisa login)
		Sesuai
	Else
		Tidaksesuai
	End if
	End method
Analisisi CCTV ()
	If (CCTV =2 && CCTV baik =2)
		sesuai
	Else
		Tidaksesuai
	End if
	End method
If (method analisiskelistrikan&& method analisis LCD && method analisislampu&& method analisiskipasangin&& method analisisAC  && method analisis internet &&analisis CCTV)
	sesuai
Else
	Tidaksesuai
End if
End method
String Lingkungan();
Menganalisiskondisi
if ( kondisi == bersih) 
makasesuai
Else tidaksesuai

End else
End Method
Method void kebersihan ()

	

MethodSirkulasiudara()
	If ( sirkulasi == lancar )
		Tampilkansesuai
	Else 
		Tampilantidaksesuai
Methodpencahayaan()
	If( 250 >= cahaya<=350 )
		Tampilkansesuai
	Else 
		Tampilkantidaksesuai
Methodkelembapan()
	If( 70 >= lembab<= 80 )
		Tampilkansesuai
	Else 
		TampilkanTidaksesuai
Methodsuhu ()
	If( 25 >= lembab<=35 )
		Tampilkansesuai
	Else 
		Tampilkantidaksesuai
End 
Metod void kenyamanan;
input

Metod void analisiskebisingan()
	If(kondisi=tidakbising)
		Makasesuai
	Else 	
		Tidaksesuai

Metod void analisisbau()
	If(kondisi=tidakbau)
		Makasesuai
	Else 	
		Tidaksesuai

Metodvoid analisiskebocoran()
	If(kondisi=tidakbocor)
		Makasesuai
	Else 	
		Tidaksesuai

Metodvoid analisiskerusakan()
	If(kondisi=tidakrusak)
		Makasesuai
	Else 	
		Tidaksesuai
Metodkeamananruang()
Metodvoidanalisiskeausan()
	If(kondisi=tidakrusak)
		Makasesuai
	Else 	
		Tidaksesuai
Metodkekokohan()
	If  kekokohahsamadenganyatampikansesuai
Else tampilkantidaksesuai
MetodanalisisPJ()
If  getjendelaada==sesuai
 Else taksesuai
Metodanaliskeamanan()
If analysis keamanan = amanmakasesuai
Else tidaksesuai	



CLASS 4
Metodtampilkan()
	Gunakanarayuntukmenampilkanperulangan
	Tampilkansemuametodsepertihitungrasiodls



Test Code
metod data()
1.	Masukkan inputan berupa string
Metodmasukan data ruang ()
`	1.   Masukkan data jumlahbarangberupa integer 
Metodhitungluas ()
1.	Menghitung luas ruangan dari perhitungan panjang * lebar
Metodbentukruang()
1.	Menentukan kesesuaian ruangan apabila panjang dan lebarnya berbeda maka ruangan tidak sesuai
2.	Jikan panjang dan lebarnya berbeda maka ruangan sesuai
Metodrasioluas()
1.	Hasil dari perhitungan luas dibagi dengan jumlah kursi yang ada untuk menentukan rasio luas
2.	Apabila hasil perhitungan rasioluas>=0,5 maka ruangan sesuai
3.	Jika <0,5 maka ruangan tidak sesuai
Metodanalisispintu
1.	Apabila jumlah pintu pada suatu ruangan >=1 dan jumlah jendela>=2 maka ruangan sesuai
2.	Jika tidak ruangan tidak sesuai 

Test code Metodposisisarana
1.	Menginputkan jumlah steker berupa int
2.	Menginputkan kondisi steket berupa string
3.	Menginputkan posisi steker berupa string
4.	Sesudah menginputkan jumlah, kondisi dan posisi steker kemudian memproses method analisis kelistrikan 
5.	Menginputkan jumlah kabel LCD berupa int
6.	Menginputkan kondisi kabel LCD berupa string
7.	Menginputkan posisi kabel LCD
8.	Sesudah menginputkan  jumlah, kondisi, dan posisi kabel LCD kemudian memanggil method analisis LCD
9.	Menginputkan jumlah dan kondisi lampu berupa int dan string
10.	Menginputkan posisi lampu berupa sring
11.	Sesudah menginputkan jumlah, kondisi dan posisi lampu kemudian memanggil method analisis lampu
12.	Menginputkan jumlah dan kondisi kipas angin berupa int dan string
13.	Menginputkan posisi kipas angin berupa string
14.	Sesudah menginputkan jumlah, kondisi dan posisi kipas angin kemudian memanggil method analisis kipas angin
15.	Menginputkan jumlah dan posisi AC berupa int dan string
16.	Menginputkan posisi AC berupa string
17.	Sesudah menginputkan jumlah, kondisi dan posisi kemudian memanggil method analisis AC 
18.	Menginputkan SSID berupa int
19.	Menginputkan bandwidth berupa string
20.	Sesudah menginputkan SSID dan bandwidth kemudian memanggil method analisis internet
21.	Menginputkan jumlah dan kondisi CCTV berupa int dan string
22.	Menginputkan posisi CCTV berupa string
23.	Sesudah menginputkan jumlah, kondisi dan posisi CCTV kemudian memanggil analisis CCTV

TestcodeMetodLingkungan
1.	Menginputkan kondisi berupa string.
2.	Menganalisis seluruh kondisi, seperti kondisi jendela, pintu, dsb.
3.	Jika kondisi analisis = “bersih”, maka pernyataan “benar” .
4.	Jika kondisi analisis = “kotor”, maka pernyataan “salah”..
Test code MetodKenyamanan
1.	Menginputkan kondisi berupa string
2.	Menganalisis kondisi Sirkulasi udara, pencahayaan, kelembapan, suhu
3.	Jika kondisi analisis = “Benar “ maka tampilannya sesuai
4.	Jika kondisi analisis = “salah” maka tampilannya tidak sesuai
5.	Output berupa “Sesuai” atau “tidak sesuai” dari kondisi kebersihan yang di inputkan
Metodkenyamanan()
1.	Inputkankondisiberupa string
Metodanalisiskebisingan()
1.	Apabilakondisitidakbisingmaka “sesuai”
2.	Jikakondisibisingmaka “tidaksesuai”
Metodanalisisbau()
1.	Apabilakondisitidakbaumaka “sesuai”
2.	Jikakondisibaumaka “tidaksesuai”
Metodanalisiskebocoran()
1.	Apabilakondisitidakbocormaka “sesuai”
2.	Jikakondisibocormaka “tidaksesuai”
Metodanalisiskerusakan()
1.	Apabilakondisitidakrusakmaka “sesuai”
2.	Jikakondisirusakmaka “tidaksesuai”
Metodanalisiskeausan()
1.	Buatmetodkekokohan,analisiskuncipintudankeamanan
2.	Di dalamnyaberisikanfungsi if else
3.	Apabilasemuakeadaansesuaimakatampilkansesuai
4.	Jikatidaktampilkantidaksesuai	



