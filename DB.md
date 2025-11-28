sap.ui.define([
    "com/infineum/cms/dbmaintenancequalificationmaster/controller/BaseController",
    "sap/ui/model/json/JSONModel",
    "sap/ui/model/Filter",
    "sap/ui/model/FilterOperator",
    "sap/m/MessageToast"
], function (BaseController, JSONModel, Filter, FilterOperator, MessageToast) {
    "use strict";

    return BaseController.extend("com.infineum.cms.dbmaintenancequalificationmaster.controller.Edit", {

        onInit: function () {
            const oRouter = sap.ui.core.UIComponent.getRouterFor(this);
            oRouter.getRoute("RouteEdit").attachPatternMatched(this._onRouteMatched, this);
            // Same model structure as Dashboard
            const oMain = new JSONModel({
                filter: {
                    vendor: "",
                    vendorName: "",
                    qualification: "",
                    qualificationName: ""
                },
                tableData: [] // editable rows
            });
            this.getView().setModel(oMain, "mainModel");

            this._sVendorLastSuggestionPrefix = "";
            this._sQualLastSuggestionPrefix = "";
        },
        _onRouteMatched: function () {
            const oModel = this.getView().getModel("mainModel");
            oModel.setData({
                filter: {
                    vendor: "",
                    vendorName: "",
                    qualification: "",
                    qualificationName: ""
                },
                tableData: []
            });

            // Optional: If you want data to auto-load
            // this.onSearch();
        },

        // Vendor Suggestion 
        onSuggestVendor: function (oEvent) {
            const sValue = oEvent.getParameter("suggestValue").trim();
            const oInput = oEvent.getSource();
            const oDataModel = this.fnGetoDataModel();

            if (!sValue || sValue.length < 2) {
                oInput.destroySuggestionItems();
                return;
            }

            if (this._sVendorLastSuggestionPrefix === sValue) return;

            oDataModel.read("/VendValueHelpSet", {
                filters: [new Filter("Vendor", FilterOperator.StartsWith, sValue)],
                success: (oData) => {
                    this._sVendorLastSuggestionPrefix = sValue;
                    oInput.destroySuggestionItems();
                    (oData.results || []).forEach((oItem) => {
                        oInput.addSuggestionItem(new sap.ui.core.Item({
                            key: oItem.Vendor,
                            text: `${oItem.Vendor} ~ ${oItem.Name1}`
                        }));
                    });
                }
            });
        },

        onVendorSelect: function (oEvent) {
            const oItem = oEvent.getParameter("selectedItem");
            const oModel = this.getView().getModel("mainModel");
            if (oItem) {
                const sKey = oItem.getKey();
                const sText = oItem.getText();
                const sVendorName = sText.split(" ~ ")[1] || "";
                oModel.setProperty("/filter/vendor", sKey);
                oModel.setProperty("/filter/vendorName", sVendorName);
            }
        },

        onVendorInputChange: function () {
            this.getView().getModel("mainModel").setProperty("/filter/vendorName", "");
        },

        //   Qualification Suggestion 
        onSuggestQualification: function (oEvent) {
            const sValue = oEvent.getParameter("suggestValue").trim();
            const oInput = oEvent.getSource();
            const oDataModel = this.fnGetoDataModel();

            if (!sValue || sValue.length < 1) {
                oInput.destroySuggestionItems();
                return;
            }

            if (this._sQualLastSuggestionPrefix === sValue) return;

            oDataModel.read("/DB_QualCodSrchHlpSet", {
                filters: [new Filter("QualificationCode", FilterOperator.StartsWith, sValue)],
                success: (oData) => {
                    this._sQualLastSuggestionPrefix = sValue;
                    oInput.destroySuggestionItems();
                    (oData.results || []).forEach((oItem) => {
                        oInput.addSuggestionItem(new sap.ui.core.Item({
                            key: oItem.QualificationCode,
                            text: oItem.QualificationCode
                        }));
                    });
                }
            });
        },

        onQualificationSelect: function (oEvent) {
            const oItem = oEvent.getParameter("selectedItem");
            const oModel = this.getView().getModel("mainModel");
            if (oItem) {
                const sKey = oItem.getKey();
                oModel.setProperty("/filter/qualification", sKey);
            }
        },

        onQualificationInputChange: function () {
            this.getView().getModel("mainModel").setProperty("/filter/qualificationName", "");
        },
        onTableRowSelectToggle: function (oEvent) {
            const bSelected = oEvent.getParameter("selected");
            const ctx = oEvent.getParameter("listItem").getBindingContext("mainModel");

            ctx.getModel().setProperty(ctx.getPath() + "/isRowSelected", bSelected);
        },
        onTSInfoBtnPress: function () {
            const oModel = this.fnGetoDataModel();
            const oMain = this.getView().getModel("mainModel");
            const aTableData = oMain.getProperty("/tableData") || [];

            // Get selected rows
            const aSelected = aTableData
                .filter(row => row.isRowSelected)
                .map(item => ({
                    ZquaCode: item.ZquaCode,
                    Vendor: item.Vendor,
                    ZquaText: item.ZquaText,
                    ActivityNo: item.ActivityNo,
                    Zqualification: item.Zqualification,
                    Userid: item.Userid
                }));

            if (aSelected.length === 0) {
                this.fnShowMessageToast("Please select at least one row.");
                return;
            }

            const oPayload = {
                Flag: "D",
                DB_CHG_QuaHdrToQuaMNav: aSelected,     // <-- NAVIGATION NAME FOR QUALIFICATION
                DB_CHG_QuaHdrToQuaResNav: {}           // <-- RESPONSE NAV
            };

            this.oBusyDialog.open();

            oModel.create("/DB_ChgQualificationHdrSet", oPayload, {
                success: (oData) => {
                    const sFlag = oData?.DB_CHG_QuaHdrToQuaResNav?.Flag;

                    if (sFlag === "S") {
                        this.fnShowMessageToast("Selected records deleted successfully.");
                        this.onSearch();   // refresh table after delete
                    } else {
                        const sErr = oData?.DB_CHG_QuaHdrToQuaResNav?.Error || "Error while deleting.";
                        this.fnShowMessageDialog(sErr, "Error");
                    }
                },
                error: () => {
                    this.fnShowMessageDialog("Internal Server Error while deleting.", "Error");
                },
                finally: () => {
                    this.oBusyDialog.close();
                }
            });
        },


        //  Search  
        onSearch: function () {
            const oMain = this.getView().getModel("mainModel");
            const oFilterData = oMain.getProperty("/filter");
            const oDataModel = this.fnGetoDataModel();
            const oThat = this;

            if (!oFilterData.vendor || oFilterData.vendor.trim() === "") {
                this.fnShowMessageToast("Vendor is mandatory.");
                oMain.setProperty("/tableData", []);
                return;
            }

            const aFilters = [
                new Filter("Vendor", FilterOperator.EQ, oFilterData.vendor)
            ];
            if (oFilterData.qualification) {
                aFilters.push(new Filter("ZquaCode", FilterOperator.EQ, oFilterData.qualification));
            }

            oMain.setProperty("/tableData", []);
            this.oBusyDialog.show();

            oDataModel.read("/DB_GetQuMastSet", {
                filters: aFilters,
                success: function (oData) {
                    oThat.oBusyDialog.hide();
                    const aRows = oData.results || [];

                    aRows.forEach(o => delete o.__metadata);
                    oMain.setProperty("/tableData", aRows);
                },
                error: function () {
                    oThat.oBusyDialog.hide();
                    oThat.fnShowMessageToast("Error fetching data");
                }
            });
        }

    });
});
