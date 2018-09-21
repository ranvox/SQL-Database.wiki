Query 1

 ` 
public DataTable GetDataSP(string Server, string Catalog, string ProcedureName, List<SqlParameter> ListSqlParams = null)
    {
        DataTable myDT = new DataTable();

        MyConnection = sqlcon.MyConnection(Catalog, Server);
        SqlConnection _Conn = new SqlConnection(MyConnection);
        try
        {
            _Conn.Open();

            SqlCommand MyCommand = new SqlCommand(ProcedureName, _Conn);
            MyCommand.CommandType = CommandType.StoredProcedure;
            //Add parameters
            if (ListSqlParams != null)
            {
                SqlParameter _SQLParameter;
                int i = 0; //ParameterCount
                int ParameterCount = ListSqlParams.Count;
                if (ParameterCount > 0)
                {
                    for (i = 0; i < ParameterCount; i++)
                    {
                        _SQLParameter = new SqlParameter();
                        _SQLParameter = ListSqlParams[i];
                        MyCommand.Parameters.Add(_SQLParameter);
                    }
                }
            }
            SqlDataAdapter _da = new SqlDataAdapter(MyCommand);
            DataTable dt = new DataTable();
            _da.Fill(dt);
            myDT = dt;
        }
        finally
        {
            _Conn.Close();
        }

        return myDT;

    }`

Query 2

`public DataTable GetData(string Server, string Catalog, string SQLQuery, List<SqlParameter> ListSqlParams = null)
    {
        DataTable myDT = new DataTable();

        MyConnection = sqlcon.MyConnection(Catalog, Server);
        SqlConnection _Conn = new SqlConnection(MyConnection);
        try
        {
            _Conn.Open();

            SqlCommand MyCommand = new SqlCommand(SQLQuery, _Conn);
            //MyCommand.CommandType = CommandType.StoredProcedure;
            //Add parameters
            if (ListSqlParams != null)
            {
                SqlParameter _SQLParameter;
                int i = 0; //ParameterCount
                int ParameterCount = ListSqlParams.Count;
                if (ParameterCount > 0)
                {
                    for (i = 0; i < ParameterCount; i++)
                    {
                        _SQLParameter = new SqlParameter();
                        _SQLParameter = ListSqlParams[i];
                        MyCommand.Parameters.Add(_SQLParameter);
                    }
                }
            }
            SqlDataAdapter _da = new SqlDataAdapter(MyCommand);
            DataTable dt = new DataTable();
            _da.Fill(dt);
            myDT = dt;
        }
        finally
        {
            _Conn.Close();
        }

        return myDT;

    }`

Non-Query
`public bool ExecuteSQL(string Server, string Catalog, string ProcedureName, List<SqlParameter> ListSqlParams = null)
    {
        MyConnection = sqlcon.MyConnection(Catalog, Server);
        SqlConnection _Conn = new SqlConnection(MyConnection);

        try
        {
            _Conn.Open();

            SqlCommand MyCommand = new SqlCommand(ProcedureName, _Conn);
            MyCommand.CommandType = CommandType.StoredProcedure;
            //Add parameters
            if (ListSqlParams != null)
            {
                SqlParameter _SQLParameter;
                int i = 0; //ParameterCount
                int ParameterCount = ListSqlParams.Count;
                if (ParameterCount > 0)
                {
                    for (i = 0; i < ParameterCount; i++)
                    {
                        _SQLParameter = new SqlParameter();
                        _SQLParameter = ListSqlParams[i];
                        MyCommand.Parameters.Add(_SQLParameter);
                    }
                }
            }
            MyCommand.ExecuteNonQuery();
            return true;
        }
        catch
        {
            return false;
        }
        finally
        {
            _Conn.Close();
        }

    }`
