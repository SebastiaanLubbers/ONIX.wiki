```xml
<xs:element name="CopyrightStatement">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="CopyrightYear" maxOccurs="unbounded" />
            <xs:element ref="CopyrightOwner" minOccurs="0" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXCopyrightStatement](.attachments/ONIXCopyrightStatement.png)
