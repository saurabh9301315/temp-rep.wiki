 <!-- Change Log  -->
                                    <Button
                                        tooltip="Change Log"
                                        icon="sap-icon://history"
                                        type="Emphasized"
                                        press=".onOpenChangeLog"
                                        enabled="{= !${mainModel>isNewEntry}}"

                                    />

  <items>
                <ColumnListItem>
                    <Text text="{mainModel>WorkOrder}" />
                    <Text text="{mainModel>Operation}" />
                    <Text
                        text="{path: 'mainModel>WSDate', type: 'sap.ui.model.type.Date', formatOptions: {pattern: 'dd.MM.yyyy'}}" />
                    <Text text="{mainModel>Zfls}" />
                    <Text text="{mainModel>LabCode}" />
                    <Text text="{mainModel>Activity}" wrapping="true" />
                    <Text text="{mainModel>User}" />
                    <Text
                        text="{path: 'mainModel>Time', type: 'sap.ui.model.type.Date', formatOptions: {pattern: 'dd.MM.yyyy'}}" />
                    <Text text="{mainModel>CreatedAt}" />
                </ColumnListItem>
            </items>