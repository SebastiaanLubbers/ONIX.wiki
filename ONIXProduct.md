```xml
<xs:element name="Product">
    <xs:complexType>
        <xs:sequence>
            <xs:element ref="RecordReference" />
            <xs:element ref="NotificationType" />
            <xs:element ref="DeletionText" minOccurs="0" />
            <xs:element ref="RecordSourceType" minOccurs="0" />
            <xs:element ref="RecordSourceIdentifier" minOccurs="0" maxOccurs="unbounded" />
            <xs:element ref="RecordSourceName" minOccurs="0" />
            <xs:element ref="ProductIdentifier" maxOccurs="unbounded" />
            <xs:element ref="Barcode" minOccurs="0" maxOccurs="unbounded" />
            <xs:element name="DescriptiveDetail" minOccurs="0" >
                <xs:complexType>
                    <xs:sequence>
                        <xs:element ref="ProductComposition" />
                        <xs:element ref="ProductForm" />
                        <xs:element ref="ProductFormDetail" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="ProductFormFeature" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="ProductPackaging" minOccurs="0" />
                        <xs:element name="ProductFormDescription" minOccurs="0" >
                            <xs:complexType>
                                <xs:simpleContent>
                                    <xs:extension base="dt.NonEmptyString">
                                        <xs:attributeGroup ref="languageAttribute" />
                                    </xs:extension>
                                </xs:simpleContent>
                            </xs:complexType>
                        </xs:element>
                        <xs:element ref="TradeCategory" minOccurs="0" />
                        <xs:element ref="PrimaryContentType" minOccurs="0" />
                        <xs:element ref="ProductContentType" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="Measure" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="CountryOfManufacture" minOccurs="0" />
                        <xs:element ref="EpubTechnicalProtection" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="EpubUsageConstraint" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="MapScale" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="ProductClassification" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="ProductPart" minOccurs="0" maxOccurs="unbounded" />
                        <xs:choice minOccurs="0">
                            <xs:element ref="Collection" maxOccurs="unbounded" />
                            <xs:element ref="NoCollection" />
                        </xs:choice>
                        <xs:element ref="TitleDetail" maxOccurs="unbounded" />
                        <xs:sequence minOccurs="0">
                            <xs:element ref="ThesisType" />
                            <xs:element name="ThesisPresentedTo" minOccurs="0" >
                                <xs:complexType>
                                    <xs:simpleContent>
                                        <xs:extension base="dt.NonEmptyString">
                                            <xs:attributeGroup ref="languageAttribute" />
                                        </xs:extension>
                                    </xs:simpleContent>
                                </xs:complexType>
                            </xs:element>
                            <xs:element ref="ThesisYear" minOccurs="0" />
                        </xs:sequence>
                        <xs:choice>
                            <xs:sequence>
                                <xs:element ref="Contributor" maxOccurs="unbounded" />
                                <xs:element name="ContributorStatement" minOccurs="0" >
                                    <xs:complexType>
                                        <xs:complexContent>
                                            <xs:extension base="Flow">
                                                <xs:attributeGroup ref="languageAttribute" />
                                                <xs:attributeGroup ref="textformatAttribute" />
                                            </xs:extension>
                                        </xs:complexContent>
                                    </xs:complexType>
                                </xs:element>
                            </xs:sequence>
                            <xs:element ref="NoContributor" minOccurs="0" />
                        </xs:choice>
                        <xs:element ref="Conference" minOccurs="0" maxOccurs="unbounded" />
                        <xs:choice>
                            <xs:sequence>
                                <xs:element ref="EditionType" minOccurs="0" maxOccurs="unbounded" />
                                <xs:element ref="EditionNumber" minOccurs="0" />
                                <xs:element ref="EditionVersionNumber" minOccurs="0" />
                                <xs:element name="EditionStatement" minOccurs="0" >
                                    <xs:complexType>
                                        <xs:simpleContent>
                                            <xs:extension base="dt.NonEmptyString">
                                                <xs:attributeGroup ref="languageAttribute" />
                                            </xs:extension>
                                        </xs:simpleContent>
                                    </xs:complexType>
                                </xs:element>
                            </xs:sequence>
                            <xs:element ref="NoEdition" minOccurs="0" />
                        </xs:choice>
                        <xs:element name="ReligiousText" minOccurs="0" >
                            <xs:complexType>
                                <xs:choice>
                                    <xs:element name="Bible">
                                        <xs:complexType>
                                            <xs:sequence>
                                                <xs:element ref="BibleContents" maxOccurs="unbounded" />
                                                <xs:element ref="BibleVersion" maxOccurs="unbounded" />
                                                <xs:element ref="StudyBibleType" minOccurs="0" />
                                                <xs:element ref="BiblePurpose" minOccurs="0" maxOccurs="unbounded" />
                                                <xs:element ref="BibleTextOrganization" minOccurs="0" />
                                                <xs:element ref="BibleReferenceLocation" minOccurs="0" />
                                                <xs:element ref="BibleTextFeature" minOccurs="0" maxOccurs="unbounded" />
                                            </xs:sequence>
                                        </xs:complexType>
                                    </xs:element>
                                    <xs:sequence>
                                        <xs:element ref="ReligiousTextIdentifier" />
                                        <xs:element ref="ReligiousTextFeature" maxOccurs="unbounded" />
                                    </xs:sequence>
                                </xs:choice>
                            </xs:complexType>
                        </xs:element>
                        <xs:element ref="Language" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="Extent" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="Illustrated" minOccurs="0" />
                        <xs:element ref="NumberOfIllustrations" minOccurs="0" />
                        <xs:element name="IllustrationsNote" minOccurs="0" >
                            <xs:complexType>
                                <xs:complexContent>
                                    <xs:extension base="Flow">
                                        <xs:attributeGroup ref="languageAttribute" />
                                        <xs:attributeGroup ref="textformatAttribute" />
                                    </xs:extension>
                                </xs:complexContent>
                            </xs:complexType>
                        </xs:element>
                        <xs:element ref="AncillaryContent" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="Subject" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="NameAsSubject" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="AudienceCode" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="Audience" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="AudienceRange" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element name="AudienceDescription" minOccurs="0" >
                            <xs:complexType>
                                <xs:complexContent>
                                    <xs:extension base="Flow">
                                        <xs:attributeGroup ref="languageAttribute" />
                                        <xs:attributeGroup ref="textformatAttribute" />
                                    </xs:extension>
                                </xs:complexContent>
                            </xs:complexType>
                        </xs:element>
                        <xs:element ref="Complexity" minOccurs="0" maxOccurs="unbounded" />
                    </xs:sequence>
                </xs:complexType>
            </xs:element>
            <xs:element name="CollateralDetail" minOccurs="0" >
                <xs:complexType>
                    <xs:sequence>
                        <xs:element ref="TextContent" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="CitedContent" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="SupportingResource" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="Prize" minOccurs="0" maxOccurs="unbounded" />
                    </xs:sequence>
                </xs:complexType>
            </xs:element>
            <xs:element name="ContentDetail" minOccurs="0" >
                <xs:complexType>
                    <xs:sequence>
                        <xs:element ref="ContentItem" maxOccurs="unbounded" />
                    </xs:sequence>
                </xs:complexType>
            </xs:element>
            <xs:element name="PublishingDetail" minOccurs="0" >
                <xs:complexType>
                    <xs:sequence>
                        <xs:element ref="Imprint" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="Publisher" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="CityOfPublication" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="CountryOfPublication" minOccurs="0" />
                        <xs:element ref="PublishingStatus" minOccurs="0" />
                        <xs:element name="PublishingStatusNote" minOccurs="0" >
                            <xs:complexType>
                                <xs:complexContent>
                                    <xs:extension base="Flow">
                                        <xs:attributeGroup ref="languageAttribute" />
                                        <xs:attributeGroup ref="textformatAttribute" />
                                    </xs:extension>
                                </xs:complexContent>
                            </xs:complexType>
                        </xs:element>
                        <xs:element ref="PublishingDate" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="LatestReprintNumber" minOccurs="0" />
                        <xs:element ref="CopyrightStatement" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="SalesRights" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="ROWSalesRightsType" minOccurs="0" />
                        <xs:element ref="SalesRestriction" minOccurs="0" maxOccurs="unbounded" />
                    </xs:sequence>
                </xs:complexType>
            </xs:element>
            <xs:element name="RelatedMaterial" minOccurs="0" >
                <xs:complexType>
                    <xs:sequence>
                        <xs:element ref="RelatedWork" minOccurs="0" maxOccurs="unbounded" />
                        <xs:element ref="RelatedProduct" minOccurs="0" maxOccurs="unbounded" />
                    </xs:sequence>
                </xs:complexType>
            </xs:element>
            <xs:element ref="ProductSupply" minOccurs="0" maxOccurs="unbounded" />
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

![ONIXProduct](.attachments/ONIXProduct.png)
