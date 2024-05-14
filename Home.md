## PDF Editing

img2pdf *.jpg --output combined.pdf

split or merge PDFs can be done with pdftk


compress pdf: https://itsfoss.com/compress-pdf-linux/

gs -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 -dPDFSETTINGS=/prepress -dNOPAUSE -dQUIET -dBATCH -sOutputFile=compressed_PDF_file.pdf input_PDF_file.pdf

