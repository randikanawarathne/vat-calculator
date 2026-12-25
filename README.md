# VAT Calculator

A desktop app that works out prices before VAT from prices that include it. Built with Python, Tkinter and SQLite, with no other packages to install.

## Features

- Calculate several items at once, with running totals
- Set any VAT rate (the default is 20%)
- Save calculations and open them again later
- Export to CSV or HTML
- Back up and restore saved calculations

## Run it

```bash
python vat_calculator_pro.py
```

Some Linux systems install Tkinter separately, usually as `python3-tk`. Saved calculations go into `vat_calculator.db` in the folder you run the app from.

To build a Windows program, run `pip install pyinstaller`, then `pyinstaller "VAT Calculator Pro.spec"`.

## License

MIT
