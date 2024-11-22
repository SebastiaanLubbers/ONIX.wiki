```xml
<xs:element name="SupportingResource">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="ResourceContentType" />
            <xs:element ref="ContentAudience" maxOccurs="unbounded" />
            <xs:element ref="ResourceMode" />
            <xs:element ref="ResourceFeature" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="ResourceVersion" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXSupportingResource](.attachments/ONIXSupportingResource.png)
