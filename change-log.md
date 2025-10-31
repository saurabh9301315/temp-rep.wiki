<core:FragmentDefinition xmlns="sap.m" xmlns:core="sap.ui.core">
    <Dialog
        id="idChangeLogDialog"
        title="Change Log"
        draggable="true"
        resizable="true"
        contentWidth="90%"
        contentHeight="65%"
        stretch="{device>/system/phone}">

        <Table items="{path: 'mainModel>/changeLog'}">
             <columns>
        <Column width="8rem">
            <Text text="Work Order"/>
        </Column>

        <Column width="8rem">
            <Text text="Operation"/>
        </Column>

        <Column width="13rem">
            <Text text="Work Summary Number"/>
        </Column>

        <Column width="13rem">
            <Text text="Work Summary Date"/>
        </Column>

        <!-- ?? Made this column wider -->
        <Column width="15rem">
            <Text text="Activity"/>
        </Column>

        <Column width="10rem">
            <Text text="User"/>
        </Column>

        <Column width="8rem">
            <Text text="Date"/>
        </Column>

        <Column width="8rem">
            <Text text="Time"/>
        </Column>
    </columns>
            <items>
                <ColumnListItem>
                    <Text text="{mainModel>WorkOrder}" />
                    <Text text="{mainModel>Operation}" />
                    <Text text="{mainModel>WSNumber}" />
                    <Text text="{path: 'mainModel>WSDate', type: 'sap.ui.model.type.Date', formatOptions: {pattern: 'dd.MM.yyyy'}}" />
                    <Text text="{mainModel>Activity}" wrapping="true"/>
                    <Text text="{mainModel>User}" />
                    <Text text="{path: 'mainModel>Time', type: 'sap.ui.model.type.Date', formatOptions: {pattern: 'dd.MM.yyyy'}}" />
                    <Text text="{mainModel>CreatedAt}" />
                </ColumnListItem>
            </items>
        </Table>

        <endButton>
            <Button text="Close" press=".onCloseChangeLog" />
        </endButton>
    </Dialog>
</core:FragmentDefinition>