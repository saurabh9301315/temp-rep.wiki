   onOpenChangeLog: function (oEvent) {

           
            // extra code
             const oThat = this;
                  const oView = this.getView();
            const oMainModel = this.fnGetMainModel();

            // Get User Input Values for WORK_ORDER or OP_NUMBER
            const sRowPath = oEvent.getSource().getParent().getBindingContextPath();
            const sWorkOrder = oMainModel.getProperty(sRowPath + "/Order");
            const sOperationNum = oMainModel.getProperty(sRowPath + "/Vornr");
            const sFls =  oMainModel.getProperty(sRowPath + "/Zfls");
            const sLab = oMainModel.getProperty(sRowPath + "/ZlabCode");
            const sDate = oMainModel.getProperty(sRowPath + "/Ztsdat");
           

    // Load Change Log Fragment
    if (!this._pChangeLogDialog) {
        this._pChangeLogDialog = sap.ui.core.Fragment.load({
            id: oView.getId(),
            name: "com.infineum.cms.timesheet.view.fragments.ChangeLog",
            controller: this
        }).then(function (oDialog) {
            oView.addDependent(oDialog);
            return oDialog;
        });
    }

    this._pChangeLogDialog.then((oDialog) => {
        const oPayload = {
           
            Flag: "T",
            CL_CHGLOG_HdrToReqNav: [
                {
                    WoNumber: sWorkOrder,
                    OpNo: sOperationNum,
                    Zdate: sDate || "/Date(1758672000000)/",
                    Zfls: sFls,
                    LabCode: sLab || "I.AGATID",
                    WsNumber:""
                }
            ],
            CL_CHGLOG_HdrToResNav: []
        };
 const oModel = this.getView().getModel();
      oModel.create("/CL_CHGLOG_HDRSet", oPayload, {
            success: function (oData) {
                oThat.oBusyDialog.hide();

                const aResults = oData.CL_CHGLOG_HdrToResNav?.results || [];

                const formatTime = (timeValue) => {
                    if (!timeValue) return "";
                    if (typeof timeValue === "string") {
                        const match = timeValue.match(/PT(\d+)H(\d+)M(\d+)S/);
                        if (match) {
                            const h = match[1].padStart(2, "0");
                            const m = match[2].padStart(2, "0");
                            const s = match[3].padStart(2, "0");
                            return `${h}:${m}:${s}`;
                        }
                        return timeValue;
                    }
                    if (typeof timeValue === "object" && timeValue.ms !== undefined) {
                        const totalSeconds = Math.floor(timeValue.ms / 1000);
                        const h = Math.floor(totalSeconds / 3600).toString().padStart(2, "0");
                        const m = Math.floor((totalSeconds % 3600) / 60).toString().padStart(2, "0");
                        const s = (totalSeconds % 60).toString().padStart(2, "0");
                        return `${h}:${m}:${s}`;
                    }
                    if (typeof timeValue === "number") {
                        const totalSeconds = Math.floor(timeValue / 1000);
                        const h = Math.floor(totalSeconds / 3600).toString().padStart(2, "0");
                        const m = Math.floor((totalSeconds % 3600) / 60).toString().padStart(2, "0");
                        const s = (totalSeconds % 60).toString().padStart(2, "0");
                        return `${h}:${m}:${s}`;
                    }
                    return "";
                };

                const aChangeLogData = aResults.map(item => ({
                    WorkOrder: item.WoNumber,
                    Operation: item.OpNo,
                    Zfls: item.Zfls,
                    WSDate: item.Zdate,
                    LabCode:item.LabCode,
                    Activity: item.Activity,
                    User: item.CreatedBy,
                    Time: item.CreatedOn,
                    CreatedAt: formatTime(item.CreatedAt)
                }));

                oMainModel.setProperty("/changeLog", aChangeLogData);
                oDialog.open();
            },
            error: function (oError) {
                oThat.oBusyDialog.hide();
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
