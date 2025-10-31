sap.ui.define([], function () {
    "use strict";

    return {
        get: function (oThat) {
            // Extract Data
            const oMainModel = oThat.fnGetMainModel();
            function formatWsDate(sDate) {
                if (!sDate) return "";

                //  SAP /Date(1760659200000)/ format
                const sapDateMatch = /\/Date\((\d+)\)\//.exec(sDate);
                if (sapDateMatch) {
                    const timestamp = parseInt(sapDateMatch[1], 10);
                    const date = new Date(timestamp);
                    const day = String(date.getDate()).padStart(2, "0");
                    const month = String(date.getMonth() + 1).padStart(2, "0");
                    const year = date.getFullYear();
                    return `${day}.${month}.${year}`;
                }

                // Normal JS date string like "Fri Oct 17 2025 ..."
                const dateObj = new Date(sDate);
                if (isNaN(dateObj.getTime())) return sDate; // return original if invalid

                const day = String(dateObj.getDate()).padStart(2, "0");
                const month = String(dateObj.getMonth() + 1).padStart(2, "0");
                const year = dateObj.getFullYear();
                return `${day}.${month}.${year}`;
            }
            // New function: format date like "29 Oct 2025" 
            function formatHeaderDate(dateInput) {
                if (!dateInput) return "";

                // Handle SAP format like "/Date(1760659200000)/"
                const sapDateMatch = /\/Date\((\d+)\)\//.exec(dateInput);
                let dateObj;

                if (sapDateMatch) {
                    const timestamp = parseInt(sapDateMatch[1], 10);
                    dateObj = new Date(timestamp);
                } else {
                    dateObj = new Date(dateInput);
                }

                if (isNaN(dateObj.getTime())) return "";

                const day = dateObj.getDate();
                const monthNames = ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"];
                const month = monthNames[dateObj.getMonth()];
                const year = dateObj.getFullYear();

                return `${day} ${month} ${year}`;
            }



            // Unit Rate Table

            let aUnitRateHrsTable = oMainModel.getProperty("/wsData/WSVendorToUnitHrsRateNav/results") || [];

            // Horuly rate Table
            let aHrlyRateHrsTable = oMainModel.getProperty("/wsData/WSVendorToHrlyHrsRateNav/results") || [];

            // WO Table

            let aWOStatusTable = oMainModel.getProperty("/wsData/WSVendorToWSDetailsNav/results") || [];

            // If Unit Rate Table has no data show one empty row 
            if (aUnitRateHrsTable.length === 0) {
                aUnitRateHrsTable = [{
                    Ztsdat: "", ZlabCode: "", Zlevel: "", Zarbei1: "",
                    Zarbei1Txt: "", ZserviceMaster: "", Znumber: "",
                    ZserviceTxt: "", Zuom: "", Zuntpr: "", Ztotpr: ""
                }];
            }

            // If Hourly Rate Table has no data  show one empty row
            if (aHrlyRateHrsTable.length === 0) {
                aHrlyRateHrsTable = [{
                    Ztsdat: "", ZlabCode: "", Zlevel: "", Zarbei2: "",
                    Zarbei2Txt: "", ZserviceMaster: "", Znumber: "",
                    ZserviceTxt: "", Zuom: "", Zuntpr: "", Ztotpr: ""
                }];
            }

            // If WO Status Table has no data  show one empty row
            if (aWOStatusTable.length === 0) {
                aWOStatusTable = [{
                    ZwsNumber: " ", Ztsdat: " ", Zcost: " ", AvgHrlyCost: " ",
                    TotUnitRate: " ", TotHrlyRate: " ", OverallLimit: " ",
                    ResidualHrlyRate: " ", Status: " ", ZapprovedBy: " "
                }];
            }




            const vendorName = oMainModel.getProperty("/wsData/Name1");
            const workSummaryNumber = oMainModel.getProperty("/wsData/ZwsNumber");
            const currentDate = new Date().toISOString().split('T')[0];
            const workOrder = oMainModel.getProperty("/wsData/WSVendorToWODetailsNav/WorkOrder");
            const fls = oMainModel.getProperty("/wsData/WSVendorToWODetailsNav/Fls");
            const OperationNum = oMainModel.getProperty("/wsData/WSVendorToWODetailsNav/Operationno");
            const shortText = oMainModel.getProperty("/wsData/WSVendorToWODetailsNav/OpShortTxt");
            const approvedHours = oMainModel.getProperty("/wsData/WSVendorToWODetailsNav/ApprovedHours");
            const overAllLim = oMainModel.getProperty("/wsData/WSVendorToWODetailsNav/OverallLimit");
            const uom = oMainModel.getProperty("/wsData/WSVendorToWODetailsNav/OverallLimitUOM");
            const mx = oMainModel.getProperty("/wsData/WSVendorToWODetailsNav/MX");
            const overAllLimUom = oMainModel.getProperty("/wsData/WSVendorToWODetailsNav/OverallLimitUOM");
            const Wbs = oMainModel.getProperty("/wsData/ZwbsNumber");

            const totalUnitRateHrs = aUnitRateHrsTable.reduce((sum, r) => sum + parseFloat(r.Zarbei1 || 0), 0); // <-- added
            const totalHrlyRateHrs = aHrlyRateHrsTable.reduce((sum, r) => sum + parseFloat(r.Zarbei2 || 0), 0);   // <-- added
            const totalUnitRatePrice = aUnitRateHrsTable.reduce((sum, r) => sum + parseFloat(r.Ztotpr || 0), 0); // <-- added
            const totalHrlyRatePrice = aHrlyRateHrsTable.reduce((sum, r) => sum + parseFloat(r.Ztotpr || 0), 0); // <-- added
            const totalOverallPrice = totalUnitRatePrice + totalHrlyRatePrice; // <-- added

            // UnitRt Table
            const unitRateArray = [
                [
                    { text: 'Unit Rate Section', bold: true, colSpan: 13, alignment: 'center', fontSize: 15 },
                    {}, {}, {}, {}, {}, {}, {}, {}, {}, {}, {}, {}
                ],
                [
                    { text: 'Sr.No.', bold: true },
                    { text: 'Execution Date', bold: true },
                    { text: 'Labor Code', bold: true },
                    { text: 'Level', bold: true },
                    { text: 'Unit hrs', bold: true },
                    { text: 'Unit rate hrs activity description', bold: true },
                    { text: '  ', bold: true },
                    { text: 'Service Master', bold: true },
                    { text: 'Quantity', bold: true },
                    { text: 'Service short text', bold: true },
                    { text: 'UoM', bold: true },
                    { text: 'Unit Price', bold: true },
                    { text: 'Total price', bold: true }
                ]
            ]

            // Unit Rate Table rows
            aUnitRateHrsTable.forEach((oRow, i) => {
                const hasData = oRow.Ztsdat || oRow.ZlabCode || oRow.Zarbei1Txt || oRow.Zuntpr || oRow.Ztotpr;

                const unitPrice = parseFloat(oRow.Zuntpr);
                const totalPrice = parseFloat(oRow.Ztotpr);
                const unitPriceText = hasData && !isNaN(unitPrice) && oRow.Zuntpr !== "" ? unitPrice.toFixed(2) : "";
                const totalPriceText = hasData && !isNaN(totalPrice) && oRow.Ztotpr !== "" ? totalPrice.toFixed(2) : "";

                unitRateArray.push([
                    { text: hasData ? (i + 1).toString() : "" }, // No Sr.No if blank
                    { text: formatWsDate(oRow.Ztsdat) },
                    { text: oRow.ZlabCode },
                    { text: oRow.Zlevel },
                    { text: oRow.Zarbei1 },
                    { text: oRow.Zarbei1Txt },
                    { text: ' ' },
                    { text: oRow.ZserviceMaster },
                    { text: oRow.Znumber },
                    { text: oRow.ZserviceTxt },
                    { text: oRow.Zuom },
                    { text: unitPriceText, alignment: 'center' },
                    { text: totalPriceText, alignment: 'center' }
                ]);
            });


            // HourlyitRt Table
            const HourlyRateArray = [
                [
                    { text: 'Hourly Rate Section', bold: true, colSpan: 13, alignment: 'center', fontSize: 15 },
                    {}, {}, {}, {}, {}, {}, {}, {}, {}, {}, {}, {}
                ],
                [
                    { text: 'Sr.No.', bold: true },
                    { text: 'Execution Date', bold: true },
                    { text: 'Labor Code', bold: true },
                    { text: 'Level', bold: true },
                    { text: 'Hourly hrs', bold: true },
                    { text: 'Hourly rate hrs activity description', bold: true },
                    { text: '  ', bold: true },
                    { text: 'Service Master', bold: true },
                    { text: 'Quantity', bold: true },
                    { text: 'Service short text', bold: true },
                    { text: 'UoM', bold: true },
                    { text: 'Unit Price', bold: true },
                    { text: 'Total price', bold: true }
                ],
            ]
            //hourly rt table
            aHrlyRateHrsTable.forEach((oRow, i) => {
                const hasData = oRow.Ztsdat || oRow.ZlabCode || oRow.Zarbei2Txt || oRow.Zuntpr || oRow.Ztotpr;

                const unitPrice = parseFloat(oRow.Zuntpr);
                const totalPrice = parseFloat(oRow.Ztotpr);
                const unitPriceText = hasData && !isNaN(unitPrice) && oRow.Zuntpr !== "" ? unitPrice.toFixed(2) : "";
                const totalPriceText = hasData && !isNaN(totalPrice) && oRow.Ztotpr !== "" ? totalPrice.toFixed(2) : "";

                HourlyRateArray.push([
                    {
                        text: (
                            Object.values({
                                Ztsdat: oRow.Ztsdat,
                                ZlabCode: oRow.ZlabCode,
                                Zlevel: oRow.Zlevel,
                                Zarbei2: oRow.Zarbei2,
                                Zarbei2Txt: oRow.Zarbei2Txt,
                                ZserviceMaster: oRow.ZserviceMaster,
                                Znumber: oRow.Znumber,
                                ZserviceTxt: oRow.ZserviceTxt,
                                Zuom: oRow.Zuom,
                                Zuntpr: oRow.Zuntpr,
                                Ztotpr: oRow.Ztotpr
                            }).some(val => val && val.toString().trim() !== '')
                        ) ? (i + 1).toString() : " ",
                        alignment: 'center',
                        minHeight: 15
                    },

                    { text: hasData ? formatWsDate(oRow.Ztsdat) : "" },
                    { text: hasData ? oRow.ZlabCode : "" },
                    { text: hasData ? oRow.Zlevel : "" },
                    { text: hasData ? oRow.Zarbei2 : "" || '' },
                    { text: hasData ? oRow.Zarbei2Txt : "" || '' },
                    { text: '' },
                    { text: hasData ? oRow.ZserviceMaster : "" || '' },
                    { text: hasData ? oRow.Znumber : "" || '' },
                    { text: hasData ? oRow.ZserviceTxt : "" || '' },
                    { text: hasData ? oRow.Zuom : "" },
                    { text: hasData ? unitPriceText : "" || '', alignment: 'center' },
                    { text: hasData ? totalPriceText : "" || '', alignment: 'center' }
                ]);
            });

            // WO Table 
            var WOStatusArray = [
                [
                    { text: 'WS N°', bold: true, fillColor: '#F2F2F2', alignment: 'center' },
                    { text: 'WS date', bold: true, fillColor: '#F2F2F2', alignment: 'center' },
                    { text: `Cost ${overAllLimUom}`, bold: true, fillColor: '#F2F2F2', alignment: 'center' },
                    { text: `Hourly average ${overAllLimUom}/hr`, bold: true, fillColor: '#F2F2F2', alignment: 'center' },
                    { text: 'Unit rate hrs', bold: true, fillColor: '#F2F2F2', alignment: 'center' },
                    { text: 'Hourly rate hrs', bold: true, fillColor: '#F2F2F2', alignment: 'center' },
                    { text: '% of overall limit', bold: true, fillColor: '#F2F2F2', alignment: 'center' },
                    { text: 'Remaining hourly rate hours', bold: true, fillColor: '#F2F2F2', alignment: 'center' },
                    { text: 'Status', bold: true, fillColor: '#F2F2F2', alignment: 'center' },
                    { text: 'Approved by', bold: true, fillColor: '#F2F2F2', alignment: 'center' }
                ]
            ];

            // Table body (rows)
            // Table body (rows)
            aWOStatusTable.forEach(function (row, index) {
                const hasData = row.ZwsNumber || row.Ztsdat || row.Zcost || row.Status;
                const isLastRow = hasData && index === aWOStatusTable.length - 1;

                WOStatusArray.push([
                    {
                        text: row.Final ? "Final" : (row.ZwsNumber || ""),
                        alignment: 'center',
                        bold: !!row.Final
                    },
                    { text: formatWsDate(row.Ztsdat), alignment: 'center' },
                    { text: hasData && row.Cost ? parseFloat(row.Cost).toFixed(2) : "" || '', alignment: 'center' },
                    { text: hasData && row.AvgHrlyCost ? parseFloat(row.AvgHrlyCost).toFixed(2) : "" || '0.00', alignment: 'center' },
                    { text: hasData && row.TotUnitRate ? parseFloat(row.TotUnitRate).toFixed(1) : "" || '0.0', alignment: 'center' },
                    { text: hasData && row.TotHrlyRate ? parseFloat(row.TotHrlyRate).toFixed(1) : "" || '0.0', alignment: 'center' },
                    { text: hasData && row.OverallLimit ? parseFloat(row.OverallLimit).toFixed(2) : "" || '0.00', alignment: 'center' },
                    { text: hasData && row.ResidualHrlyRate ? parseFloat(row.ResidualHrlyRate).toFixed(1) : "" || '0.0', alignment: 'center' },
                    { text: (row.Status || ''), alignment: 'center' },
                    { text: (row.ZapprovedBy || ''), alignment: 'center' }
                ]);
            });

            // TOTAL ROW (FOOTER)
            // Calculate totals 
            const totalCost = aWOStatusTable.reduce((sum, r) => sum + parseFloat(r.Cost || r.Zcost || 0), 0);

            const totalUnitRate = aWOStatusTable.reduce((sum, r) => sum + parseFloat(r.TotUnitRate || 0), 0);
            const totalHrlyRate = aWOStatusTable.reduce((sum, r) => sum + parseFloat(r.TotHrlyRate || 0), 0);
            const totalAvgHrly = totalCost / (totalUnitRate + totalHrlyRate);
            const totalOverallLimit = aWOStatusTable.reduce((sum, r) => sum + parseFloat(r.OverallLimit || 0), 0);
            const totalResidualHrlyRate = aWOStatusTable.reduce((sum, r) => sum + parseFloat(r.ResidualHrlyRate || 0), 0);
            const lastWsDate =
                aWOStatusTable.length > 0
                    ? formatWsDate(aWOStatusTable[aWOStatusTable.length - 1].Ztsdat)
                    : "";
            //check final 


            // Footer row: Totale under WS N° only
            WOStatusArray.push([
                { text: 'Totale', bold: true, fillColor: '#FFFF00', alignment: 'left' }, // under WS N°
                { text: lastWsDate, bold: true, fillColor: '#FFFF00', alignment: 'center' },
                { text: totalCost.toFixed(2), bold: true, fillColor: '#FFFF00', alignment: 'center' },
                { text: totalAvgHrly.toFixed(2), bold: true, fillColor: '#FFFF00', alignment: 'center' },
                { text: totalUnitRate.toFixed(1), bold: true, fillColor: '#FFFF00', alignment: 'center' },
                { text: totalHrlyRate.toFixed(1), bold: true, fillColor: '#FFFF00', alignment: 'center' },
                { text: totalOverallLimit.toFixed(2), bold: true, fillColor: '#FFFF00', alignment: 'center' },
                { text: '', bold: true, fillColor: '#FFFF00', alignment: 'center' },
                { text: '', fillColor: '#FFFF00' },
                { text: '', fillColor: '#FFFF00' } // Approved by blank
            ]);

            // Get the latest execution date across both Unit Rate and Hourly Rate tables
            const allDates = [
                ...aUnitRateHrsTable.map(r => r.Ztsdat),
                ...aHrlyRateHrsTable.map(r => r.Ztsdat)
            ].filter(Boolean); // remove empty/null

            let latestExecutionDate = "";
            if (allDates.length > 0) {
                const latestTimestamp = Math.max(...allDates.map(d => {
                    const match = /\/Date\((\d+)\)\//.exec(d);
                    return match ? parseInt(match[1], 10) : new Date(d).getTime();
                }));
                latestExecutionDate = formatHeaderDate(latestTimestamp);
            }

            const matchingRow = aWOStatusTable.find(item => String(item.ZwsNumber) === String(workSummaryNumber));

            // helper to safely check Final flag (boolean or common SAP truthy values)
            function isFinalFlag(val) {
                if (val === true) return true;
                if (!val) return false;
                const s = String(val).trim().toLowerCase();
                return (s === "x" || s === "y" || s === "1" || s === "true");
            }

            // determine header label
            const headerText = (matchingRow && isFinalFlag(matchingRow.Final))
                ? "Work Summary Final"
                : `Work Summary ${workSummaryNumber}`;


            // Create PDF document definition using pdfMake syntax
            return {
                pageOrientation: 'landscape',
                pageMargins: [20, 20, 20, 20],
                content: [
                    {
                        table: {
                            widths: ['*'],
                            body: [
                                [
                                    {
                                        // Vendor info section
                                        stack: [
                                            // Top horizontal line (full width)
                                            {
                                                canvas: [],
                                                margin: [0, 0, 0, 5]
                                            },
                                            // Row with text
                                            {
                                                columns: [
                                                    {
                                                        width: 380,
                                                        text: `${vendorName}  C/o INFINEUM`,
                                                        bold: true,
                                                        fontSize: 13,
                                                        margin: [2, 15, 5, 3],
                                                        border: [true, true, true, true]
                                                    },

                                                    {
                                                        width: '*',
                                                        text: `${headerText} at ${latestExecutionDate || formatHeaderDate(new Date())}`,
                                                        bold: true,
                                                        fontSize: 14,
                                                        margin: [25, 15, 5, 3],
                                                        border: [true, true, true, true]
                                                    }


                                                ]
                                            },

                                            // Vertical line between columns
                                            {
                                                canvas: [
                                                    { type: 'line', x1: 380, y1: 0, x2: 380, y2: -45, lineWidth: 1 }
                                                ],
                                                margin: [23, 2, 0, -3]
                                            },
                                            // Bottom horizontal line and vertical line at end
                                            {
                                                canvas: [
                                                    { type: 'line', x1: 0, y1: 0, x2: 650, y2: 0, lineWidth: 1 },
                                                    { type: 'line', x1: 650, y1: 0, x2: 650, y2: -44, lineWidth: 1 }
                                                ],
                                                margin: [-4, 2, 0, 10]
                                            }
                                        ]
                                    }
                                ],
                                [
                                    {
                                        table: {
                                            widths: ['*'],
                                            body: [
                                                [
                                                    {
                                                        text: [
                                                            { text: 'WO: ', bold: true, fontSize: 12 },
                                                            { text: `${workOrder}` },
                                                            { text: '                               ' },
                                                            { text: 'Operation: ', bold: true, fontSize: 12 },
                                                            { text: `${OperationNum}` },
                                                            { text: '                                ' },
                                                            { text: 'FLS: ', bold: true, fontSize: 12 },
                                                            { text: `${fls}` },
                                                            { text: '                                                   ' },
                                                            { text: 'WBS number: ', bold: true, fontSize: 12 },
                                                            { text: `${Wbs}` },
                                                            { text: '              ' },
                                                            { text: 'WO Type: ', bold: true, fontSize: 12 },
                                                            { text: `${mx}` }
                                                        ],
                                                        margin: [0, 6, 0, 2]
                                                    }
                                                ],
                                                [
                                                    {
                                                        text: [
                                                            { text: 'Ops Short Text: ', bold: true, fontSize: 12 },
                                                            { text: `${shortText}` },
                                                            { text: '           ' },
                                                            { text: 'Approved hrs: ', bold: true, fontSize: 12 },
                                                            { text: `${approvedHours}` },
                                                            { text: '      ' },
                                                            { text: 'Overall limit: ', bold: true, fontSize: 12 },
                                                            { text: `${overAllLim} ${overAllLimUom}` }
                                                        ],
                                                        margin: [0, 2, 0, 2]
                                                    }
                                                ]
                                            ]
                                        },
                                        layout: 'noBorders',
                                        margin: [0, 0, 0, 1]
                                    }
                                ],
                                [
                                    {
                                        table: {
                                            headerRows: 2,
                                            widths: [25, 65, 48, 22, 55, 90, 25, 62, 40, 110, 40, 50, 70],
                                            body: unitRateArray
                                        },

                                        layout: {
                                            hLineWidth: function (i, node) {
                                                // Remove the very last horizontal line (bottom border)
                                                if (i === node.table.body.length) return 0;
                                                return 1;
                                            },
                                            vLineWidth: function (i, node) {
                                                if (i === 0 || i === node.table.widths.length) return 0;
                                                return 0.5;
                                            },
                                            hLineColor: function () { return '#000000'; },
                                            vLineColor: function () { return '#000000'; },
                                            paddingLeft: function () { return 4; },
                                            paddingRight: function () { return 4; },
                                            paddingTop: function () { return 2; },
                                            paddingBottom: function () { return 2; }
                                        },
                                        margin: [-4, 0, -5, -1]
                                    }
                                ],
                                // Hourly Rate Section
                                [
                                    {
                                        table: {
                                            headerRows: 2,
                                            widths: [25, 65, 48, 22, 55, 90, 25, 62, 40, 110, 40, 50, 70],
                                            body: HourlyRateArray


                                        },
                                        layout: {
                                            hLineWidth: function (i, node) { if (i === 0) return 0; return 1; },
                                            vLineWidth: function (i, node) { if (i === 0 || i === node.table.widths.length) return 0; return 0.5; },
                                            hLineColor: function () { return '#000000'; },
                                            vLineColor: function () { return '#000000'; },
                                            paddingLeft: function () { return 4; },
                                            paddingRight: function () { return 4; },
                                            paddingTop: function () { return 2; },
                                            paddingBottom: function () { return 2; }
                                        },
                                        margin: [-4, 0, -5, 10]
                                    }
                                ],
                                // TOTALE, Media, Totale Spesa Row)
                                [
                                    // TOTALE [Hr]
                                    // Single-row summary totals, 
                                    [
                                        {
                                            table: {
                                                widths: [140, 120, 75, 125, 137, 80],
                                                body: [
                                                    [
                                                        // TOTALE [Hr]
                                                        {
                                                            stack: [
                                                                { text: 'TOTALE [Hr]', bold: true, fontSize: 12, margin: [0, 8, 0, 0] }
                                                            ],
                                                            margin: [0, 2, 0, 2],
                                                            border: [false, false, false, false]
                                                        },
                                                        // Mis/Eco, line, and 101.0 underneath (all in one cell)
                                                        {
                                                            stack: [
                                                                {
                                                                    columns: [
                                                                        { text: 'Mis', fontSize: 11, margin: [-80, 0, 1, 0] },
                                                                        { text: totalUnitRateHrs.toFixed(2), fontSize: 9, margin: [-75, 0, 1, 0] }, // <-- dynamic
                                                                        { text: totalHrlyRateHrs.toFixed(2), fontSize: 9, margin: [-70, 0, 1, 0] },
                                                                        { text: 'Eco', fontSize: 11, margin: [-70, 0, 1, 0] }
                                                                    ],
                                                                    columnGap: 22,
                                                                },
                                                                {
                                                                    canvas: [
                                                                        { type: 'line', x1: 0, y1: 0, x2: 110, y2: 0, lineWidth: 1 }
                                                                    ],
                                                                    margin: [-70, 1, 0, 0]
                                                                },
                                                                {
                                                                    text: (totalUnitRateHrs + totalHrlyRateHrs).toFixed(2), // <-- total of both hrs,
                                                                    alignment: 'center',
                                                                    fontSize: 11,
                                                                    margin: [-140, 2, 0, 0]
                                                                }
                                                            ],
                                                            border: [false, false, false, false],
                                                            margin: [0, 0, 0, 0]
                                                        },
                                                        // Media column
                                                        {
                                                            columns: [
                                                                { text: `Media [${overAllLimUom} / Hr]`, bold: true, fontSize: 11, margin: [-50, 12, 1, 0] },
                                                                { text: (totalOverallPrice / (totalUnitRateHrs + totalHrlyRateHrs)).toFixed(2), fontSize: 10, alignment: 'left', margin: [-5, 12, 20, 0] }
                                                            ],
                                                            columnGap: 5, // adjust for spacing between label and value
                                                            border: [false, false, false, false]
                                                        }
                                                        ,
                                                        // Totale Spesa column
                                                        {
                                                            stack: [
                                                                { text: `TOTALE SPESA [${overAllLimUom}]`, bold: true, fontSize: 11, margin: [5, 12, 0, 0] },

                                                            ],
                                                            border: [false, false, false, false]
                                                        },
                                                        // Empty right cell, for perfect rightmost alignment of grand total
                                                        {
                                                            stack: [

                                                                { text: totalUnitRatePrice.toFixed(2), bold: true, fontSize: 14, alignment: 'center', margin: [0, -2, 0, 2] },
                                                                {
                                                                    canvas: [
                                                                        { type: 'line', x1: 0, y1: 0, x2: 150, y2: 0, lineWidth: 1 },
                                                                        { type: 'line', x1: 150, y1: 0, x2: 150, y2: -25, lineWidth: 1 },
                                                                        { type: 'line', x1: 0, y1: 0, x2: 0, y2: -25, lineWidth: 1 },
                                                                        { type: 'line', x1: 150, y1: 0, x2: 150, y2: 25, lineWidth: 1 },
                                                                        { type: 'line', x1: 0, y1: 0, x2: 0, y2: 25, lineWidth: 1 },
                                                                        // { type: 'line', x1: 150, y1: 0, x2: 150, y2: -25, lineWidth: 1 }
                                                                    ],
                                                                    margin: [0, 0, 0, -20]
                                                                },
                                                                { text: totalHrlyRatePrice.toFixed(2), bold: true, fontSize: 14, alignment: 'center', margin: [0, -2, 0, 2] },


                                                            ],
                                                            border: [false, false, false, false],
                                                            margin: [0, 3, 0, 0]
                                                        },
                                                        {
                                                            text: totalOverallPrice.toFixed(2),
                                                            bold: true,
                                                            fontSize: 13,
                                                            alignment: 'center',
                                                            margin: [5, 12, -40, 0],
                                                            border: [false, false, false, false]  // adjust vertical position slightly below
                                                        }
                                                    ]
                                                ]
                                            },
                                            layout: {
                                                hLineWidth: function (i, node) {
                                                    if (i === 1) return 0;
                                                    return 1;
                                                },
                                                vLineWidth: function (i, node) { return 1; },
                                                hLineColor: function () { return '#000'; },
                                                vLineColor: function () { return '#000'; },
                                                paddingLeft: function (i) { return 4; },
                                                paddingRight: function (i) { return 4; },
                                                paddingTop: function (i) { return 2; },
                                                paddingBottom: function (i) { return 2; }
                                            },
                                            margin: [0, 0, 0, 0]
                                        }
                                    ],

                                ],
                                // WO STATUS TABLE
                                [
                                    {
                                        table: {
                                            widths: [30, 55, 50, 100, 75, 80, 80, 120, 50, 65],
                                            body: WOStatusArray
                                        },
                                        margin: [28, 25, 0, 0],
                                        layout: {
                                            hLineWidth: function (i, node) { if (i === 0) { return 0; } return 0.5; },
                                            vLineWidth: function (i, node) { return 0.5; },
                                            hLineColor: function (i, node) { return i === node.table.body.length - 1 ? '#000000' : '#C0C0C0'; },
                                            vLineColor: function (i, node) { return '#C0C0C0'; },
                                            paddingLeft: function () { return 2; },
                                            paddingRight: function () { return 2; },
                                            paddingTop: function () { return 4; },
                                            paddingBottom: function () { return 4; }
                                        }
                                    }
                                ]
                            ]
                        },
                        layout: {
                            hLineWidth: function (i, node) {
                                if (i == 1 || i == 2) return 0;
                                return 1;
                            },
                            vLineWidth: function () { return 1; },
                            hLineColor: function () { return '#000'; },
                            vLineColor: function () { return '#000'; }
                        },
                        margin: [-6, 0, 0, 0]
                    }
                ],
                defaultStyle: {
                    fontSize: 9
                }
            };
        },
    };
});

