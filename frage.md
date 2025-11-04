<core:FragmentDefinition
    xmlns="sap.m"
    xmlns:core="sap.ui.core">
    <Dialog
        id="idChangeLogDialog"
        title="Change Log"
        draggable="true"
        resizable="true"
        contentWidth="150%"
        contentHeight="90%"
        stretch="{device>/system/phone}">
        <Table items="{path: 'mainModel>/changeLog'}">
            <columns>
                <Column width="7rem" hAlign="Center">
                    <Text text="Work Order" />
                </Column>

                <Column width="6rem" hAlign="Center">
                    <Text text="Operation" />
                </Column>

                <Column width="6rem" hAlign="Center">
                    <Text text="Date" />
                </Column>
                <Column width="9rem" hAlign="Center">
                    <Text text="FLS" />
                </Column>
                <Column width="9rem" hAlign="Center">
                    <Text text="Labor Code" />
                </Column>

                <Column width="25rem" >
                    <Text text="Activity" />
                </Column>

                <Column width="6rem" hAlign="Center">
                    <Text text="User" />
                </Column>

                <Column width="5rem" hAlign="Center">
                    <Text text="Date" />
                </Column>

                <Column width="6rem" hAlign="Center">
                    <Text text="Time" />
                </Column>
            </columns>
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
        </Table>

        <endButton>
            <Button text="Close" press=".onCloseChangeLog" />
        </endButton>
    </Dialog>
</core:FragmentDefinition>