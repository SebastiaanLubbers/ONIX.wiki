```xml
<xs:element name="TitleDetail">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="TitleType" />
            <xs:element ref="TitleElement" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXTitleDetail](.attachments/ONIXTitleDetail.png)
