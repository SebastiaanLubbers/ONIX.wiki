```xml
<xs:element name="Contributor">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="SequenceNumber" minOccurs="0" />
            <xs:element ref="ContributorRole" maxOccurs="unbounded" />
            <xs:element ref="FromLanguage" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="ToLanguage" minOccurs="0" maxOccurs="unbounded" />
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
            <xs:element ref="AlternativeName" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="ContributorDate" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="ProfessionalAffiliation" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="BiographicalNote" minOccurs="0" />
            <xs:element ref="Website" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="ContributorDescription" minOccurs="0" />
            <xs:element ref="UnnamedPersons" minOccurs="0" />
            <xs:element ref="ContributorPlace" minOccurs="0" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXContributor](.attachments/ONIXContributor.png)
