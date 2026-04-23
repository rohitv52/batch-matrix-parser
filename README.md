# Batch Matrix Parser

This Python Tkinter app designed to extract matrix data from an uploaded image and export the results to an Excel workbook (`.xlsx`), with each detected matrix written to its own worksheet.

## User Flow

1. Start on the intro screen.
2. Upload one image that contains matrix content.
3. Review the selected image before extraction.
4. Export and save the generated Excel file.

## Output

- File format: `.xlsx`
- Worksheet organization: one matrix per sheet
- Matrix reading order: row by row, from left to right

## Using the Tool

1. Ensure you have Python locally installed
1. Download the [Python script](app.py)
2. Open a terminal at the download location and run the following command:

```bash
python app.py
```