```xml
<xs:element name="Language">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="LanguageRole" />
            <xs:element ref="LanguageCode" />
            <xs:element ref="CountryCode" minOccurs="0" />
            <xs:element ref="ScriptCode" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXLanguage](.attachments/ONIXLanguage.png)
