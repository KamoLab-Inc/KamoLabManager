# KamoLab Manager

kamoLabManager is a tool to easily manage your Excel data and images together.

Support This Project & Custom Development:

KamoLab Manager is free and open-source under the MIT License.

• If this tool saves you time or helps your business, please consider donating to support our ongoing research and development.

• Support via Card / Apple Pay / Google Pay / Link / amazon Pay
/Cash App Pay:
 https://buy.stripe.com/cNi3cv1ga2xh9iJ8bof7i00

• Support via Bank Transfer / Wise: 
　https://wise.com/pay/business/kamolabinc

• If your company needs specific features, customization, or dedicated support, please contact us.
　Manager@kamolab.co
　https://kamolab.co

## Key Features

* **Excel Import:** Add new records from a prepared Excel workbook (.xlsx) without retyping.

* **No Installation Required:** No setup or software installation is needed.

* **Browser Only:** Just open the single `KamoLab_Manager.html` file in Chrome or Edge.

* **100% Offline & Private:** Everything runs offline on your computer. Your data and images stay inside your browser and are never sent to external servers.

---

## Practical Examples (What You Can Manage)

You can import your Excel lists, then add photos and notes to each record. Use KamoLab Manager for everyday organization as well as work.

Business customer lists
Medical records

Research data

Personal assets and photos
If you want to keep this data out of the cloud because of concerns about AI training or data breaches, you can run KamoLab Manager entirely offline in your browser and take the app with you as a single file.

Other uses
Home inventory: Add photos and track each item, its quantity, brand, and storage location.

Recipes: Store photos of each dish along with the ingredients and cooking instructions.

Photos and hobby collections: Sort photos by event, date, or location and add your own notes.

Contacts: Save each person’s photo, organization, and activity history.

---

## How to Use KamoLab Manager

Download `KamoLab_Manager.html` and double-click it to open it in **Chrome** or **Edge**. The public version starts with no records.

#### Step A: Prepare Your Excel File

See the included file `Excel_Guide.jpg` for guidance.

`Excel_Guide.jpg` uses a customer list as an example.

1. Open Excel and name the worksheet **`Contacts`**.

2. Put the headers in row 1 and enter one record per row. Each record needs a Name. Leave Record number blank for automatic numbering.

3. Add any of the following optional column headers in Row 1 to organize your details:

Column = `Column Header`  | Description | Example | Example
A = `Record number`  | ID or item number | `1` | `101` |
B = unused
C = `Date added`  | Date of entry or purchase | `2026-12-20` | `2026-11-15` |
D = `Category`  | Group or tag | Main Dish | Clothing |

E = `Name`(Required)  | Item title or name | Beef Curry | Winter Jacket |

F = `Country or region`  | Location, origin, or storage place | Japan | Bedroom Closet |

G = `Organization or role`  | Sub-category, brand, or source | Home Menu | Size L / Navy |

H = `Field or details`  | Notes, ingredients, or specifications | Beef, onions, carrots, spices | Cleaned before storage |

I = `Email`  | Email address | | supplier@example.com |

J = `Website` 　| Website address | | https://example.com |

K = `Extra field` 　| Additional detail | Serves 4 | Qty: 2 |

L = `Next action` 　| Planned follow-up | Try a mild version | Check stock next month |

M = `Notes` 　| Free-text notes | Freeze leftovers | Spare buttons in pocket |

Use A and C–M as shown in the sample. B is unused. The app matches recognized headers by name. Record type and Task status are set in the app.

#### Step B: One-Click Import

1. Save your Excel file as an Excel Workbook (**`.xlsx`**).

2. In KamoLab Manager, click **`Add from Excel`** and select your `.xlsx` file, then review and confirm the proposed additions. All rows will be imported immediately. Rows without a name, names already present, and conflicting record numbers are skipped. Existing records stay as saved.

---

Attach Multiple Photos at Once (Bulk Image Linking)

After importing rows from Excel, you can attach `.png` or `.jpg` images to all of them in bulk.The app saves bulk-attached images as JPEG

Click **`Link images in bulk`**.

Enter a **starting record number**.

Keep the same KamoLab Manager browser tab open without reloading it, the app displays “Last Excel import: ○ records in import order” and automatically checks the box ☑. The images are sorted by filename and attached to the newly added records in import order. If there are no recently added records, the app displays “Enter a first record number.”

Select your `.png` or `.jpg`  image files, review the preview to confirm the matches, and save.

---

4. Add or Edit Individual Records Manually

You can also add single entries directly in the app or update existing ones anytime:

Click **`New record`**, enter a title or name, attach a photo if needed, and click **`Save changes`**.

Use the search bar and filters on the main screen to find, view, or edit any record.

*(Tip: To explore the app with sample data first, click **`Import profiles (JSON)`** and select `Sample_Data.json`.)*

---

5. Back Up & Restore Your Data

* **Why Backup Matters:** Because records are stored inside your web browser, clearing browser data or switching computers will remove them.

* **How to Back Up:** Click **`Back up (JSON)`** regularly. This downloads a single `.json` backup file containing all your text records and images.

* **How to Restore or Update:** When moving to a newer version of `KamoLab_Manager.html` or another PC, click **`Restore JSON`**, and select your backup file. *(Note: Restoring replaces the current database in the browser.)*

## Important Notes & Specifications

* **Storage estimate:** With 10 GB available and one 133 KB image per record on average, 50,000 records is a rough estimate. The images alone total about 6.65 GB before encoding. Actual space use depends on image size, browser storage and record data. Performance at this scale has not been verified.

* **Privacy & Responsibility:** Records may contain personal or sensitive information. Because all data stays locally on your device, you are responsible for managing and securing your files appropriately.

* **Browser Compatibility:** Tested primarily on Chrome and Edge. Compatibility with other browsers has not yet been verified.

---

## Contributing & License

* **Community Feedback:** KamoLab, Inc. is an independent R&D company, not a traditional software vendor. This tool was designed by KamoLab, Inc. with implementation and review support from AI. Bug reports, testing feedback, and code improvements are welcome (see `CONTRIBUTING.md`).

With their permission, we will list contributors’ names and links to their websites or LinkedIn profiles on the KamoLab website and in the app.

* **License:** Distributed under the **MIT License** (`LICENSE`), without warranty. This is an independent tool and is not affiliated with any other organization.
