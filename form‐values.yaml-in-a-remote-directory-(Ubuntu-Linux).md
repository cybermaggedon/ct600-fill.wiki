# yaml data in Remote directory
_Running with the custom data in a directory outside GitHub controlled directory_

Assuming you have Installed Python venv (virtual environment) and jsonnet support [by following instructions through this link] (https://github.com/cybermaggedon/ixbrl-reporter-jsonnet/wiki/InitialJsonnetExampleOnUbuntu24.04%E2%80%90CT)

Assuming your data is in a subdirectory called ./my-accounts/ in a file called form-values.yaml

Using the viewer ct600-fill

## Install
```
git clone git@github.com:cybermaggedon/ct600-fill.git ct600-fill
pip install PyPDF2
export PYTHONPATH=.//:$PYTHONPATH
pip install reportlab
```
## Run
```
cd ct600-fill
python ct600_fill --ct600 CT600-2025-v3.pdf --spec spec-ct600-2025-v3.json --input ../my-accounts/form-values.yaml --output ../output.pdf
```
## Output
output is in ../output.pdf

## Notes
* The CT600-....pdf in ct600-fill is the latest from [HMRC page with the CT600 form (2026)](https://www.gov.uk/government/publications/corporation-tax-company-tax-return-ct600-2015-version-3)
* _ct600_ is the template pdf that will be populated with the form-values
* _spec_ hints to the pdf generator, where the fields are located within the ct600 pdf.
* _input_ is the values that will be applied to the ct600 pdf.

