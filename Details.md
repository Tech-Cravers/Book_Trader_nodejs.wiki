**The basic structural flowchart is as following :**
DATABASE SELECTION : For selection of a good database follow
Database selection criteria
● A reliable monitoring and alerting system.
● Support for backup and restore.
● Reasonable upgrade and migration costs.
● An active support community.
● Ease of performance tuning.
● Ease of troubleshooting
Additionally,
➢ Google Drive provides the best suit for our utilities.
Most of the data is already present on google drive and it is even very
easily accessible by its user friendly UI.
➢ It's free and easily usable .
➢ Google API has a very huge community to aid if any bug or help is
needed.
➢ It has a very wide range of functionality and authentication features
like service account, Oauth clients.
➢ MongoDB was also a viable choice but due to its more functionality
required a high skill set we used google as our choice.
SERVER TOOL SELECTION :
The selection of servers will serve as the backbone of our webpage following
are the widely used selection criteria.
● Your Performance Requirements
● When Choosing a Dedicated Server Consider Potential Downtime
● Stable Security Features
● Technology Advancements
● Consider Scalability
● Your Budget
● Technical Support
● Backup Services
● Network Quality
● Available Control Panel Options
We Used Heroku Server to Deploy our project as it has varios perks such as
automatic deployment and free to use nature.
Server language will be the tool over which all image processing and data
management will take place. We used nodejs as the language due to its wide
application and express.js for its webpage manipulating abilities. Nodejs also provides various modules that could be integrated in the app to
enhance functionality.
PDF PARSER:
We use the pdf-parse module to analyse the pdf content in the uploaded file,
extract the image data and text to authenticate the pdf file by verification of
its name and author and various other available features such as ISBN no,
publication etc.A PDF Parser (also sometimes called PDF scraper) is a
software that can be used to extract data from PDF documents. PDF Parsers
can come in the form of libraries for developers or as standalone software
products for end-users.
PDF Parsers are used mainly to extract data from a batch of PDF files. Manual
data entry (copy & paste) is a common alternative when data needs to be
extracted from only a handful of documents.
PDF files are the go-to option for many different document types, ranging
from books, presentations, reports, brochures to invoice, and purchase
orders. While PDF offers the capability to embed rich media types and
attachments, PDF parsing solutions are typically used to extract:
Text paragraphs
Single data fields (dates, tracking numbers, …)
Tabular data (tables and lists)
Images
IMAGE RECOGNITION:
We use the tesseract module in nodejs for image processing and text
recognition. The popular library has very useful options to interact with
which makes its use easier.
Tesseract.js wraps an emscripten port of the Tesseract OCR Engine. It
works in the browser using webpack or plain script tags with a CDN and
on the server with Node.js.
Some features:
● Upgrade to tesseract v4.1.1 (using emscripten 1.39.10 upstream)
● Support multiple languages at the same time, eg: eng+chi_tra for
English and Traditional Chinese
● Supported image formats: png, jpg, bmp, pbm
● Support WebAssembly (fallback to ASM.js when browser doesn't
support)
● Support Typescript