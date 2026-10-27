A browser can't hand a link to another app: it downloads the PDF first and
opens the downloaded file. So every click is a new copy — `paper.pdf`,
`paper(1).pdf`… vimpdf is built to cope with that.

## Your place follows the paper

vimpdf recognises a paper by the permanent ID inside the PDF (or a hash of
the file), not by its file name. Opening a fresh copy of a paper you've read
before takes you back to where you left off.

## Annotations aren't lost to temporary copies

Browsers often put these files in a temporary folder and delete them later.
If you highlight such a file:

- vimpdf reminds you once that it's a temporary copy;
- `:w` refuses to save there and tells you why;
- `:saveas ~/Papers/name.pdf` saves a permanent copy with your highlights and
  continues there (`:w!` saves into the temporary file anyway, if you really
  want to).

## Back to your annotated copy

When you open another copy of a paper you've annotated, vimpdf tells you;
`:annotated` (or File → Open annotated copy) switches to it.

## Keeping Firefox's Downloads clean

In `about:config` set:

| Preference | Value |
| --- | --- |
| `browser.download.start_downloads_in_tmp_dir` | `true` |
| `browser.helperApps.deleteTempFileOnExit` | `true` |

These only affect files Firefox opens with another application (like PDFs
sent to vimpdf): those go to a temporary folder and are deleted when Firefox
quits. Files you download and save normally still go to Downloads and stay
there.

To set vimpdf as Firefox's PDF viewer, see [[Installation]].
