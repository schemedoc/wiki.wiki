Would be nice to specify a standard metadata format for package managers to supply (of course, internally they could use a different format, but a common public format would make a global Scheme package index easy to build).

Examples of package managers' current formats are below.

* License: Akku already uses [SPDX license identifiers](https://spdx.org/licenses/), great! SPDX is becoming the standard for license metadata, used even by Linux kernel and FreeBSD others.
* Could have author name and email as separate strings for easier parsing. (Are there spam concerns when including email addresses in the package metadata?)
* Akku lists exported symbols names, awesome.
* SHA hashes are also good to have nowadays.
* Overall these look good. Is any information missing?
* What are `conversion`, `implementation` and `form` in Akku?
  *The conversion field specifies if e.g. case-folding is needed; implementation says that the file is specific to a particular Scheme implementation; and form is support for multi-form files, files with multiple libraries in the same file -weinholt*

## Akku

https://akkuscm.org/

    (package-version (name (chibi html-parser)) (version "0.5.7")
      (lock
        ((location
           (url "http://snow-fort.org/s/gmail.com/alexshinn/chibi/html-parser/0.5.7/chibi-html-parser-0.5.7.tgz"))
          (content
            (sha256
              "509c4b4b79bde75c97b9f18cdf1a0c3f4ffd482b39439775bfdcae9c4dfa2a3a"))))
      (license ("BSD-3-Clause"))
      (artifacts
        (r7rs-library (name (chibi html-parser))
          (exports make-html-parser html->sxml html-strip) (form 0)
          (usage ()) (implementation #f)
          (imports
            ((scheme base) ())
            ((scheme char) ())
            ((scheme cxr) ())
            ((scheme write) ()))
          (assets ((path "chibi/html-parser.scm") (conversion #f))))))

## Black Hole (for Gambit)

http://dynamo.iro.umontreal.ca/wiki/index.php/Black_Hole

## Chicken Eggs

http://wiki.call-cc.org/chicken-projects/egg-index-5.html

## Gerbil package manager (gxpkg)

https://cons.io/guide/package-manager.html

Does not have a global package index (yet?). Instead, any supported public provider git repo can serve a package.
      
    (package: vyzo depend: ("github.com/vyzo/gerbil-cairo"))

## Guildhall (for Guile)

https://github.com/ijp/guildhall

## Guix (for Guile)

    (use-modules (guix)
                 (guix build-system gnu)
                 (guix licenses))
    
    (package
      (name "hello")
      (version "2.10")
      (source (origin
                (method url-fetch)
                (uri (string-append "mirror://gnu/hello/hello-" version
                                    ".tar.gz"))
                (sha256
                 (base32
                  "0ssi1wpaf7plaswqqjwigppsg5fyh99vdlb9kzl7c9lng89ndq1i"))))
      (build-system gnu-build-system)
      (synopsis "Hello, GNU world: An example GNU package")
      (description "Guess what GNU Hello prints!")
      (home-page "http://www.gnu.org/software/hello/")
      (license gpl3+))

## Raven

http://ravensc.com/

## snow (Scheme Now)

http://snow.iro.umontreal.ca/?tab=Packages

    (package*
     base64/v1.0.1
     (provide:
      (define (base64-substring->u8vector str start end))
      (define (base64-string->u8vector str))
      (define* (subu8vector->base64-string u8vect start end (width _)))
      (define* (u8vector->base64-string u8vect (width _))))
     (maintainer: "Scheme Now! <snow at iro.umontreal.ca>")
     (author: "Marc Feeley <feeley at iro.umontreal.ca>")
     (homepage: "http://snow.iro.umontreal.ca")
     (description: "Base64 encoding and decoding.")
     (keywords: conv i/o snow)
     (license: lgpl/v2.1)
     (require: fixnum/v1)
     (require: homovector/v1)
     (require: string/v1))

## snow-fort (R7RS snow)

http://snow-fort.org

    (package
      (maintainers "Alex Shinn <alexshinn@gmail.com>")
      (authors "Alex Shinn <alexshinn@gmail.com>")
      (version "0.5.7")
      (license bsd)
      (library
        (name
          (chibi html-parser))
        (path "chibi/html-parser.sld")
        (depends
          (scheme base)
          (scheme char)
          (scheme cxr)
          (scheme write)))
      (manual "chibi/html-parser.html")
      (description "A permissive HTML parser supporting scalable streaming with a tree folding interface."))

## Spheres (R7RS/Gambit)

http://www.schemespheres.org/spheres | https://github.com/fourthbit/spheres