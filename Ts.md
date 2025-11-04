 <!-- Change Log  -->
                                    <Button
                                        tooltip="Change Log"
                                        icon="sap-icon://history"
                                        type="Emphasized"
                                        press=".onOpenChangeLog"
                                        enabled="{= !${mainModel>isNewEntry}}"

                                    />