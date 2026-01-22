=ROW() - 3 + "3039
=ROW() + "3036"
=COUNTA(B$3:B3) + "3038"
=COUNTA($B$2:B2)+4016
===========================================================================
Opsi 3 — Buang perubahan lokal (HATI-HATI)
Kalau perubahan lokal tidak diperlukan sama sekali.
git checkout -- "SURAT MASUK MINBATA 2026.xlsx"
git pull
===========================================================================
git lfs install
git lfs track "*.zip" || git lfs track "nama-file.zip"
git add .gitattributes
git commit -m "Track zip files with Git LFS"
git add nama-file.zip
git commit -m "Add dataset"
git push -u origin master
git lfs ls-files

Jangan add file besar dulu sebelum git lfs track
Jika terlanjur:
git rm --cached namafile
git add namafile
git commit -m "Re-add file with LFS"
===========================================================================
