```xml
<xs:element name="Audience">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="AudienceCodeType" />
            <xs:element ref="AudienceCodeTypeName" minOccurs="0" />
            <xs:element ref="AudienceCodeValue" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXAudience](.attachments/ONIXAudience.png)
