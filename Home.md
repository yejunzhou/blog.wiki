class Brand(BaseModel):

    description = models.CharField(max_length=256, blank=True)
    name = models.CharField(max_length=128, unique=True, error_messages={'unique': ugettext_lazy('duplicate_brand_name')})
    status = models.SmallIntegerField(default=1)
    industries = models.ManyToManyField(Industry, db_table="brand_industry")


    class Meta:
        db_table = "brand"