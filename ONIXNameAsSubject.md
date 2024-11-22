```xml
<xs:element name="NameAsSubject">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="NameType" minOccurs="0" />
            <xs:element ref="NameIdentifier" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="PersonName" minOccurs="0" />
            <xs:element ref="PersonNameInverted" minOccurs="0" />
            <xs:sequence minOccurs="0">
                <xs:element ref="TitlesBeforeNames" minOccurs="0" />
                <xs:element ref="NamesBeforeKey" minOccurs="0" />
                <xs:element ref="PrefixToKey" minOccurs="0" />
                <xs:element ref="KeyNames" />
                <xs:element ref="NamesAfterKey" minOccurs="0" />
                <xs:element ref="SuffixToKey" minOccurs="0" />
                <xs:element ref="LettersAfterNames" minOccurs="0" />
                <xs:element ref="TitlesAfterNames" minOccurs="0" />
            </xs:sequence>
            <xs:element ref="CorporateName" minOccurs="0" />
            <xs:element ref="CorporateNameInverted" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXNameAsSubject](.attachments/ONIXNameAsSubject.png)
