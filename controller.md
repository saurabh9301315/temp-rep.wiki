 //change Log
        onOpenChangeLog: function () {
            const oView = this.getView();
            const oModel = this.getView().getModel(); // OData model
            const oMainModel = this.getView().getModel("mainModel");
            const oThat = this;
            // Work Order and Work Summary from  model
            const sWorkOrder = oMainModel.getProperty("/wsData/WSVendorToWODetailsNav/WorkOrder");
            const sWsNumber = oMainModel.getProperty("/wsData/ZwsNumber");
            const sFls = oMainModel.getProperty("/wsData/WSVendorToWODetailsNav/Fls"); 
            const sOperationNum = oMainModel.getProperty("/wsData/WSVendorToWODetailsNav/Operationno");

            if (!sWorkOrder || !sWsNumber) {
                sap.m.MessageToast.show("Work Order or Work Summary Number missing.");
                return;
            }

            //Load fragment 
            if (!this._pChangeLogDialog) {
                this._pChangeLogDialog = sap.ui.core.Fragment.load({
                    id: oView.getId(),
                    name: "com.infineum.cms.worksummary.view.fragments.ChangeLog",
                    controller: this
                }).then(function (oDialog) {
                    oView.addDependent(oDialog);
                    return oDialog;
                });
            }

            this._pChangeLogDialog.then((oDialog) => {
                oDialog.setBusy(true);

                //  payload 
                const oPayload = {
                    Workorder: sWorkOrder,
                    Flag: "W",
                    CL_CHGLOG_HdrToReqNav: [
                        {
                            WoNumber: sWorkOrder,
                            OpNo:sOperationNum,        // You can pass selected operation if available
                            Zdate: null,     // Not needed in request
                            Zfls: sFls,
                            LabCode: "",
                            WsNumber: sWsNumber
                        }
                    ],
                    CL_CHGLOG_HdrToResNav: []
                };

                //  OData request
                oModel.create("/CL_CHGLOG_HDRSet", oPayload, {
                    success: function (oData) {
                        oDialog.setBusy(false);

                       
                        const aResults = oData.CL_CHGLOG_HdrToResNav?.results || [];
                        const oDateFormatter = sap.ui.core.format.DateFormat.getDateInstance({ pattern: "dd.MM.yy" });
                        
                        const aChangeLogData = aResults.map(item => ({
                         WorkOrder: item.WoNumber,
                        Operation: item.OpNo,
                        WSNumber: item.WsNumber,
                        WSDate:   item.Zdate,
                        Activity: item.Activity,
                        User: item.CreatedBy,
                        Time: item.CreatedOn,
                        CreatedAt: item.CreatedAt
                        }));

                        //  Bind to main model property 
                        oThat.getView().getModel("mainModel").setProperty("/changeLog", aChangeLogData);

                        // Open fragment dialog
                        oDialog.open();
                    },
                    error: function (oError) {
                        oDialog.setBusy(false);
                        sap.m.MessageToast.show("Failed to fetch Change Log data");
                        console.error("Change Log Error:", oError);
                    }
                });

            });
        },
        onCloseChangeLog: function () {
            if (this._pChangeLogDialog) {
                this._pChangeLogDialog.then(function (oDialog) {
                    oDialog.close();
                });
            }
        },
