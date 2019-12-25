parquet相关配置：

    public static int getMinRowCountForPageSizeCheck(Configuration configuration) {
        return configuration.getInt("parquet.page.size.row.check.min", 100);
    }

    public static int getMaxRowCountForPageSizeCheck(Configuration configuration) {
        return configuration.getInt("parquet.page.size.row.check.max", 10000);
    }

    @Deprecated
    public static int getBlockSize(Configuration configuration) {
        return configuration.getInt("parquet.block.size", 134217728);
    }

    public static long getLongBlockSize(Configuration configuration) {
        return configuration.getLong("parquet.block.size", 134217728L);
    }

    public static int getPageSize(Configuration configuration) {
        return configuration.getInt("parquet.page.size", 1048576);
    }

    public static int getDictionaryPageSize(Configuration configuration) {
        return configuration.getInt("parquet.dictionary.page.size", 1048576);
    }

    long minAllocation = conf.getLong("parquet.memory.min.chunk.size", 1048576L);