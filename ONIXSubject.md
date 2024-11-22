```xml
<xs:element name="Subject">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="MainSubject" minOccurs="0" />
            <xs:element ref="SubjectSchemeIdentifier" />
            <xs:element ref="SubjectSchemeName" minOccurs="0" />
            <xs:element ref="SubjectSchemeVersion" minOccurs="0" />
            <xs:element ref="SubjectCode" minOccurs="0" />
            <xs:element ref="SubjectHeadingText" minOccurs="0" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXSubject](.attachments/ONIXSubject.png)
