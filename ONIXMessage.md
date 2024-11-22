```xml
<xs:element name="ONIXMessage">
    <xs:complexType>
        <xs:attribute name="release" use="required">
            <xs:simpleType>
                <xs:restriction base="xs:token">
                    <xs:enumeration value="3.0" />
                </xs:restriction>
            </xs:simpleType>
        </xs:attribute>
        <xs:sequence>
            <xs:element name="Header">
                <xs:complexType>
                    <xs:sequence>
                        <xs:element name="Sender">
                            <xs:complexType>
                                <xs:sequence>
                                    <xs:element ref="SenderIdentifier" minOccurs="0" maxOccurs="unbounded" />
                                    <xs:element ref="SenderName" minOccurs="0" />
                                    <xs:element ref="ContactName" minOccurs="0" />
                                    <xs:element ref="EmailAddress" minOccurs="0" />
                                </xs:sequence>
                            </xs:complexType>
                        </xs:element>
                        <xs:element ref="Addressee" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="MessageNumber" minOccurs="0" />
                        <xs:element ref="MessageRepeat" minOccurs="0" />
                        <xs:element ref="SentDateTime" />
                        <xs:element ref="MessageNote" minOccurs="0" />
                        <xs:element ref="DefaultLanguageOfText" minOccurs="0" />
                        <xs:element ref="DefaultPriceType" minOccurs="0" />
                        <xs:element ref="DefaultCurrencyCode" minOccurs="0" />
                    </xs:sequence>
                </xs:complexType>
            </xs:element>
            <xs:element ref="Product" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXMessage](.attachments/ONIXMessage.png) 
