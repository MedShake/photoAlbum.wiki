# Create your first album

**English** | [Français](First-album-fr)

Photo Album stores its work in a `.photoalbum` project. The project contains source configuration, extracted metadata, editorial changes, album settings and PDF preferences. Original image files are not modified.

## 1. Create a project

Choose **File → New Project**, select a `.photoalbum` file, and enter the project name. The displayed project name can later be changed without renaming the file.

## 2. Add and analyze photos

In **Photos**, choose **Add… → Local folder…**. Enable subdirectories if needed, then run **Analyze sources**. Local scans accept JPEG and PNG files (`.jpg`, `.jpeg`, `.png`).

For each photo, the application reads dimensions, EXIF orientation, capture date and GPS coordinates when available. A date may also be taken from an unambiguous filename such as `2025-06-15_14-30-45.jpg` or `20250615_143045.jpg`.

Photos without a usable date are reported and do not enter chronological album composition until a date is set. Use the actions in the photo table to set or restore a capture date, edit or restore GPS coordinates, open the image, or change how the photo is used.

## 3. Review places and captions

In **Places and captions**, review the place text produced from source metadata or reverse geocoding. Select the geographic components that should appear in the album, enter a custom place when required, and add an editorial caption.

Use `Ctrl`+click to select several compatible entries for a batch location change. Imported source descriptions remain suggestions; they are not rendered as editorial captions unless you adopt them.

## 4. Configure the album

In **Album settings**, choose:

- A4, A5, US Letter, or a custom page size;
- portrait or landscape orientation for named formats;
- templates for the four cover positions;
- optional day, month and year dividers and their placement;
- the default photo-page mode;
- optional special pages before and after the album body;
- page numbering and the optional multiple-of-four print constraint.

The default MSB photo-page mode automatically chooses layouts containing one, two or three photos according to photo orientation and available page geometry.

## 5. Check the plan

The **Plan** shows covers, body pages, dividers, special pages and technical blanks in physical order. It also reports unused photo slots, captions that exceed a template’s capacity, incompatible templates and the page-count constraint.

The optimization messages are informational: they show how many photos can still fit before a period boundary without adding another page.

## 6. Preview and export

Use **Preview** to inspect the same page compositions that are sent to the PDF renderer. Then open **PDF**, choose an output path, export content, resolution and metadata, and select **Generate PDF**.

The GUI offers 96, 150, 300 and 600 DPI. It can export the complete album, the four cover pages only, or the album body only. These PDF preferences are saved in the project; the output path is not.

For multiple sources, Synology Photos, custom pagination and command-line operations, continue with [Photo sources and metadata](Photo-sources) and [Advanced usage](Advanced-usage).
