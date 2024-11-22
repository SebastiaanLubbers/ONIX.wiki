```xml
<xs:element name="SupplyDetail">
    <xs:complexType>
        <xs:sequence>
            <xs:element name="Supplier">
                <xs:complexType>
                    <xs:sequence>
                        <xs:element ref="SupplierRole" />
                        <xs:element ref="SupplierIdentifier" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="SupplierName" minOccurs="0" />
                        <xs:element ref="TelephoneNumber" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="FaxNumber" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="EmailAddress" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="Website" minOccurs="0" maxOccurs="unbounded" />
                    </xs:sequence>
                </xs:complexType>
            </xs:element>
            <xs:element ref="SupplierOwnCoding" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="ReturnsConditions" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="ProductAvailability" />
            <xs:element ref="SupplyDate" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="OrderTime" minOccurs="0" />
            <xs:element name="NewSupplier" minOccurs="0" >
                <xs:complexType>
                    <xs:sequence>
                        <xs:element ref="SupplierIdentifier" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="SupplierName" minOccurs="0" />
                        <xs:element ref="TelephoneNumber" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="FaxNumber" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="EmailAddress" minOccurs="0" maxOccurs="unbounded" />
                    </xs:sequence>
                </xs:complexType>
            </xs:element>
            <xs:element ref="Stock" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="PackQuantity" minOccurs="0" />
            <xs:choice>
                <xs:element ref="UnpricedItemType" />
                <xs:element ref="Price" maxOccurs="unbounded" />
            </xs:choice>
            <xs:element name="Reissue" minOccurs="0" >
                <xs:complexType>
                    <xs:sequence>
                        <xs:element ref="ReissueDate" />
                        <xs:element ref="ReissueDescription" minOccurs="0" />
                        <xs:element ref="Price" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="SupportingResource" minOccurs="0" maxOccurs="unbounded" />
                    </xs:sequence>
                </xs:complexType>
            </xs:element>
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXSupplyDetail](.attachments/ONIXSupplyDetail.png)
