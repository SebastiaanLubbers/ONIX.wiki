```xml
<xs:element name="CopyrightYear">
    <xs:complexType>
        <xs:simpleContent>
            <xs:extension base="dt.NonEmptyString">
                <xs:attributeGroup ref="dateformatAttribute" />
            </xs:extension>
        </xs:simpleContent>
    </xs:complexType>
</xs:element>
```

![ONIXCopyrightYear](.attachments/ONIXCopyrightYear.png)
