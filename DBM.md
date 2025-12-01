sap.ui.define([
    "com/infineum/cms/dbmaintenancequalificationmaster/controller/BaseController",
    "sap/ui/model/json/JSONModel",
    "sap/ui/model/Filter",
    "sap/ui/model/FilterOperator",
    "sap/m/MessageToast"
], (BaseController, JSONModel, Filter, FilterOperator, MessageToast) => {
    "use strict";

    return BaseController.extend("com.infineum.cms.dbmaintenancequalificationmaster.controller.Maintain", {

        onInit: function () {
            var oData = {
                maintain: {
                    qualificode: "",
                    employeeName: "",        // Input field 1
                    laborCode: "",           // Input field 2
                    qualificationCode: "",   // Input field 3
                    qualification: "",          // <-- populate automatically
                    qualificationShortText: "",
                    vendor: ""
                },

            };

            // Set the model to the view with the name 'maintainModel'
            var oModel = new JSONModel(oData);
            this.getView().setModel(oModel, "maintainModel");
        },

        onQualCodeChange: function (oEvent) {
            const sCode = oEvent.getParameter("value") || oEvent.getSource().getValue();
            if (sCode && sCode.length > 0) {
                this._fetchQualificationEntry(sCode);
            }
        },
        _fetchQualificationEntry: function (sCode) {
            const oDataModel = this.fnGetoDataModel();
            const oModel = this.getView().getModel("maintainModel");
            const oThat = this;

            oDataModel.read("/DB_QualCodEntrySet", {
                filters: [new sap.ui.model.Filter("QualificationCode", sap.ui.model.FilterOperator.EQ, sCode)],
                success: function (oData) {
                    const oRes = oData.results?.[0];

                    if (oRes) {
                        oModel.setProperty("/maintain/qualification", oRes.Qualification || "");
                        oModel.setProperty("/maintain/qualificationShortText", oRes.QualificationText || "");
                    } else {
                        // Clear fields if invalid qualification code
                        oModel.setProperty("/maintain/qualification", "");
                        oModel.setProperty("/maintain/qualificationShortText", "");
                        oThat.fnShowMessageToast("Invalid Qualification Code.");
                    }
                },
                error: function () {
                    oThat.fnShowMessageToast("Error fetching qualification details.");
                }
            });
        },

        onSave: function () {
            // Get the model
            var oModel = this.getView().getModel("maintainModel");

            // Retrieve the values from the model
            const sQualCode = oModel.getProperty("/maintain/qualificode");
            const sShortText = oModel.getProperty("/maintain/qualificationShortText");
            const sActivity = oModel.getProperty("/maintain/laborCode");
            const sQualification = oModel.getProperty("/maintain/qualification");
            const sVendor = oModel.getProperty("/maintain/vendor");

            if (!sQualCode || !sShortText || !sActivity || !sQualification || !sVendor) {
                this.fnShowMessageDialog("Please fill all required fields.", "Validation Error");
                return;
            }


            this.fnShowMessageToast("Error ");


        },
        onClear: function () {
            // Show confirmation dialog before clearing the fields
            this.fnShowConfirmationDialog("Are you sure you want to clear all fields?", "Confirm Clear", sap.m.MessageBox.Icon.QUESTION)
                .then((bConfirmed) => {
                    if (bConfirmed) {
                        // If confirmed, clear the fields
                        var oModel = this.getView().getModel("maintainModel");
                        oModel.setProperty("/maintain", []);
                        this.fnShowMessageToast("Fields cleared successfully!");
                    }
                });
        }

    });
});
