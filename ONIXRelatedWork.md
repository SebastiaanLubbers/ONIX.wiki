```xml
<xs:element name="RelatedWork">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="WorkRelationCode" />
            <xs:element ref="WorkIdentifier" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXRelatedWork](.attachments/ONIXRelatedWork.png)
