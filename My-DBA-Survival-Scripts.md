When was the database was last restored ? #Restores
===================================================

WITH LastRestores AS
(
SELECT
    DatabaseName = [d].[name] ,
    [d].[create_date] ,
    [d].[compatibility_level] ,
    [d].[collation_name] ,
    r.*,
    RowNum = ROW_NUMBER() OVER (PARTITION BY d.Name ORDER BY r.[restore_date] DESC)
FROM master.sys.databases d
LEFT OUTER JOIN msdb.dbo.[restorehistory] r ON r.[destination_database_name] = d.Name
)
SELECT *
FROM [LastRestores]
WHERE [RowNum] = 1

=======================================================
*********** Read the SQL Error log*********************
-------------------------------------------------------
exec sys.sp_readerrorlog 0, 1, 'Failed', 'login'

=======================================================

SQL Server 2008-12-14-16

=============

Get Database Definitions (Database table Definitions) - data dictionary

================================================================================================



USE [Northwind]; 

SELECT OBJECT_SCHEMA_NAME(T.[object_id],DB_ID()) AS [Schema],   

        T.[name] AS [table_name], AC.[name] AS [column_name],   

        TY.[name] AS system_data_type, AC.[max_length],  

        AC.[precision], AC.[scale], AC.[is_nullable], AC.[is_ansi_padded]  

FROM sys.[tables] AS T   

  INNER JOIN sys.[all_columns] AC ON T.[object_id] = AC.[object_id]  

 INNER JOIN sys.[types] TY ON AC.[system_type_id] = TY.[system_type_id] AND AC.[user_type_id] = TY.[user_type_id]   

WHERE T.[is_ms_shipped] = 0  

ORDER BY T.[name], AC.[column_id]



===============================================================================================

--Script to add trigger to alert (via email) when a new login is created on the SQL Server
	--DBA Rob Knight The BigWord 2018:
IF EXISTS (SELECT * FROM sys.server_triggers
	WHERE name = 'ddl_trig_CreateLogin')
		DROP TRIGGER ddl_trig_CreateLogin
			ON ALL SERVER;
				GO
CREATE TRIGGER ddl_trig_CreateLogin
ON ALL SERVER
FOR CREATE_LOGIN
AS
-- Declare variables
DECLARE @mailSubject Nvarchar(100);
DECLARE @mailBody Nvarchar(MAX);
DECLARE @data xml;
DECLARE @text nvarchar(max);
DECLARE @user nvarchar(max);
    SET @data = EVENTDATA();
    SET @text = @data.value('(/EVENT_INSTANCE/TSQLCommand)[1]', 'nvarchar(max)');
    SET @user = @data.value('(/EVENT_INSTANCE/LoginName)[1]', 'nvarchar(max)');     
   
  IF @@ROWCOUNT > 0
  BEGIN
    --- raise the alert 
    DECLARE @EmailSubject VARCHAR(100)
    DECLARE @EmailBody NVARCHAR(4000)
    DECLARE @LoginName sysname

    SET @EmailSubject = 'DBA Failed Login Alert: Failed login attempts'
    SET @EmailBody =  'Someone has Just Created a login on the SQL Server.' + CHAR(13) + @user + CHAR (13) + @text

	EXEC DBA.[dbo].[Send_DefaultAlert]
			@emailTo = 'robert.knight@thebigword.com',
			@Subject = @EmailSubject,
			@Package = '',
			@ErrMsg = @EmailBody,
			@Severity = 'HIGH',
			@ActionReqdBy = 'DBA',
			@Note='If Possible maintain a List of who has creates Logins on the SQL servers'

  
END

================================================================================================================

Control Server:

###############



REVOKE CONTROL SERVER TO [DS\UOLPGM]

GO





SELECT login.name, perm.permission_name, perm.state_desc

FROM sys.server_permissions perm

JOIN sys.server_principals login

ON perm.grantee_principal_id = login.principal_id

WHERE permission_name = 'CONTROL SERVER';



===========================================



Page Verify - Checksum (All Databases) 

#######################################



Exec

sp_MSforeachdb '

use [?]

if (select count(*) from sys.databases where page_verify_option <2 and name=''?'' and database_id>4 and is_read_only = 0)=1

begin

alter database [?] set page_verify CHECKSUM WITH NO_WAIT

PRINT '': PAGE_VERIFY changed to CHECKSUM for database = '' + DB_NAME()

end'



#########################################

SQL Server Backup Agent Queries 



SELECT * FROM ViewLastBackup WHERE Backup_Date IS NOT NULL

ORDER BY 2 DESC,1



SELECT * FROM ViewLastBackup WHERE Backup_Date IS NULL

ORDER BY 2 DESC,1

###################################









SSISDB Reader (Reader Admin Agent Jobs) 



-- GRANT (1)

USE [SSISDB]

GO

CREATE ROLE [SSIS_reader]

GO

--GRANT SELECT ON SCHEMA::[db_datareader] TO [SSIS_reader]

--CREATE USER [ds\issjma] FROM LOGIN [ds\issjma]

ALTER ROLE [SSIS_reader] ADD MEMBER [DS\issjma]

GO

GRANT SELECT ON SCHEMA::[catalog] TO [SSIS_reader]

GO



--GRANT SELECT ON SCHEMA::[internal] TO [SSIS_reader]

GO









########################################



--QueryPlan --

##############



SELECT TOP 100 SUBSTRING(qt.TEXT, (qs.statement_start_offset/2)+1,

((CASE qs.statement_end_offset

WHEN -1 THEN DATALENGTH(qt.TEXT)

ELSE qs.statement_end_offset

END - qs.statement_start_offset)/2)+1),

qs.execution_count,

qs.total_logical_reads, qs.last_logical_reads,

qs.total_logical_writes, qs.last_logical_writes,

qs.total_worker_time,

qs.last_worker_time,

qs.total_elapsed_time/1000000 total_elapsed_time_in_S,

qs.last_elapsed_time/1000000 last_elapsed_time_in_S,

qs.last_execution_time,

qp.query_plan

FROM sys.dm_exec_query_stats qs

CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) qt

CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) qp

ORDER BY qs.total_logical_reads DESC -- logical reads

-- ORDER BY qs.total_logical_writes DESC -- logical writes

-- ORDER BY qs.total_worker_time DESC -- CPU time



Creating a Proxy Account for SQL SSISDB 

###############################################################################################################



SET NOCOUNT ON



BEGIN TRY



  -- !!!!!! TODO 1: CHANGE THESE FOUR VARIABLES AS APPLICABLE

  DECLARE @CredentialProxyNameStub varchar(50) = 'CRM_TST_SSISInterfaces',                        -- "_Cred" and "_Prox" will be added to the end of this value

          @CredentialProxyDescription varchar(150) = 'Used by CRM SSIS Interface executions.',    -- Summary Description

          @UserAccountName varchar(100) = 'ds\zz_crmsqlint_tst',                                  -- Login/Account name (i.e. Active Directory account name, including domain)

          @UserAccountPassword varchar(50) = '(Password in here)';                                   -- Login/Account password (i.e. Active Directory account password)

  DECLARE @ProxySubSystems TABLE (SubSystem_Id INT, SubSystem_Description VARCHAR(100), GrantAccessTo BIT NOT NULL)

  -- !!!!!! TODO 2: CHANGE THESE FINAL COLUMN VALUES AS APPLICABLE (Set second value to 1 to GRANT access, or 0 to not-grant access (well remove, if already granted)

  INSERT INTO @ProxySubSystems(SubSystem_Id,SubSystem_Description,GrantAccessTo) SELECT 2,  'Microsoft ActiveX Script',        0   -- NOTE: SHOULD NOLONGER USE THIS Subsystem_Id (TO BE DEPRECATED)

  INSERT INTO @ProxySubSystems(SubSystem_Id,SubSystem_Description,GrantAccessTo) SELECT 3,  'Operating System (CmdExec)',      0

  INSERT INTO @ProxySubSystems(SubSystem_Id,SubSystem_Description,GrantAccessTo) SELECT 4,  'Replication Snapshot Agent',      0

  INSERT INTO @ProxySubSystems(SubSystem_Id,SubSystem_Description,GrantAccessTo) SELECT 5,  'Replication Log Reader Agent',    0

  INSERT INTO @ProxySubSystems(SubSystem_Id,SubSystem_Description,GrantAccessTo) SELECT 6,  'Replication Distribution Agent',  0

  INSERT INTO @ProxySubSystems(SubSystem_Id,SubSystem_Description,GrantAccessTo) SELECT 7,  'Replication Merge Agent',         0

  INSERT INTO @ProxySubSystems(SubSystem_Id,SubSystem_Description,GrantAccessTo) SELECT 8,  'Replication Queue Reader Agent',  0

  INSERT INTO @ProxySubSystems(SubSystem_Id,SubSystem_Description,GrantAccessTo) SELECT 9,  'Analysis Services Query',         0

  INSERT INTO @ProxySubSystems(SubSystem_Id,SubSystem_Description,GrantAccessTo) SELECT 10, 'Analysis Services Command',       0

  INSERT INTO @ProxySubSystems(SubSystem_Id,SubSystem_Description,GrantAccessTo) SELECT 11, 'SSIS package execution',          1

  INSERT INTO @ProxySubSystems(SubSystem_Id,SubSystem_Description,GrantAccessTo) SELECT 12, 'PowerShell Script',               0



  DECLARE @CredentialName varchar(100),

          @ProxyName varchar(100);

        

  DECLARE @ExecuteSQL VARCHAR(MAX),

          @Message varchar(MAX);



  DECLARE @SubSystem_Id_Min INT = (SELECT MIN(SubSystem_Id) FROM @ProxySubSystems),

          @SubSystem_Id_Max INT = (SELECT MAX(SubSystem_Id) FROM @ProxySubSystems);

  DECLARE @SubSystem_Id_Current INT = @SubSystem_Id_Min;



  SET @CredentialName = @CredentialProxyNameStub+'_Cred';

  SET @ProxyName = @CredentialProxyNameStub+'_Prox';





  SET @Message = 'INFO: Script started.';

  PRINT @Message

  SET @Message = '';

  PRINT @Message

  SET @Message = 'INFO: Credential to be created: "'+@CredentialName+'".';

  PRINT @Message

  SET @Message = 'INFO: Proxy to be created:      "'+@ProxyName+'".';

  PRINT @Message

  SET @Message = '';

  PRINT @Message

  SET @Message = 'INFO: Proxy to be subsystem permissions to be set:';

  PRINT @Message

  SET @Message = '';

  PRINT @Message

  WHILE (@SubSystem_Id_Current <= @SubSystem_Id_Max)

  BEGIN

    SET @Message = (SELECT TOP 1 LEFT('                            '+SubSystem_Description+' ('+CAST(SubSystem_Id AS VARCHAR(10))+') : '+

                                 '                                                                                       ',100)+

                                 ''+(CASE WHEN GrantAccessTo = 1 THEN 'YES' ELSE 'no' END) FROM @ProxySubSystems WHERE SubSystem_Id = @SubSystem_Id_Current);

    IF(@Message IS NOT NULL)

    BEGIN  

      PRINT @Message

    END

    SET @SubSystem_Id_Current = @SubSystem_Id_Current+1;

  END

  SET @Message = '';

  PRINT @Message





  if NOT EXISTS (select * from sys.credentials where name = @CredentialName)

  BEGIN

    SET @ExecuteSQL = 'CREATE CREDENTIAL '+@CredentialName+' WITH IDENTITY = '''+@UserAccountName+''', SECRET = '''+@UserAccountPassword+''';'

    EXEC (@ExecuteSQL);

  END

  ELSE

  BEGIN



    IF EXISTS (SELECT 'x'

               FROM sys.credentials c

               LEFT OUTER

               JOIN msdb.dbo.sysproxies p

               ON c.credential_id = p.credential_id

               WHERE c.name = @CredentialName

               AND (p.name != @ProxyName OR c.credential_identity != @UserAccountName))

    BEGIN

      RAISERROR('CREDENTIAL ALREADY EXISTS WITH DIFFERENT PROXY NAME OR DIFFERENT USER NAME - MANUALLY RESOLVE THESE ITEMS (THIS SCRIPT ASSUMES THE CREDENTIAL DOES NOT EXIST, DOES BUT IS FOR THE SAME USER AND PROXY (OR PROXY DOES NOT EXIST).', 16,1);

    END



    IF EXISTS (SELECT 'x'

               FROM sys.credentials c

               JOIN msdb.dbo.sysproxies p

               ON c.credential_id = p.credential_id

               WHERE p.name = @ProxyName

               AND c.name != @CredentialName)

    BEGIN

      RAISERROR('PROXY ALREADY EXISTS WITH DIFFERENT CREDENTIAL NAME - MANUALLY RESOLVE THESE ITEMS (THIS SCRIPT ASSUMES THE CREDENTIAL DOES NOT EXIST, DOES BUT IS FOR THE SAME USER AND PROXY (OR PROXY DOES NOT EXIST).', 16,1);

    END





    SET @Message = 'INFO: Credential "'+@CredentialName+'" already exists with same Credential . Credential WAS NOT dropped and recreated.';

    PRINT @Message

  end



  IF NOT EXISTS (SELECT 1 FROM msdb.dbo.sysproxies WHERE name = @ProxyName)

  BEGIN

    -- creates proxy "Catalog application proxy" and assigns the credential 'CatalogApplicationCredential' to it.

    EXEC msdb.dbo.sp_add_proxy

        @proxy_name = @ProxyName,

        @enabled = 1,

        @description = @CredentialProxyDescription,

        @credential_name = @CredentialName;

  END

 

  SET @SubSystem_Id_Current = @SubSystem_Id_Min; -- Set current SubSystem_Id to min again



  SET @Message = 'INFO: Setting SubSystem access:';

  PRINT @Message

  SET @Message = '';

  PRINT @Message

  WHILE (@SubSystem_Id_Current <= @SubSystem_Id_Max)

  BEGIN

      

    SET @Message = (SELECT TOP 1 'Applying "'+SubSystem_Description+'" ('+CAST(SubSystem_Id AS VARCHAR(10))+')... ' FROM @ProxySubSystems WHERE SubSystem_Id = @SubSystem_Id_Current);

    



    SET @ExecuteSQL = (SELECT TOP 1 'EXEC msdb.dbo.sp_'+(CASE

                                                           WHEN GrantAccessTo = 1 THEN 'grant_proxy_to_'

                                                           ELSE 'revoke_proxy_from_'

                                                         END)+'subsystem @proxy_name = '+@ProxyName+', @subsystem_id = '+CAST(SubSystem_Id AS VARCHAR)+';' FROM @ProxySubSystems WHERE SubSystem_Id = @SubSystem_Id_Current); 

    PRINT @ExecuteSQL

    BEGIN try

      EXEC (@ExecuteSQL);

    END TRY

    BEGIN CATCH

      SET @Message = 'WARNING: Not applied: '+@ExecuteSQL;

      PRINT @Message

    END CATCH

    

    --SET @Message = (SELECT TOP 1 LEFT('                            '+SubSystem_Description+' ('+CAST(SubSystem_Id AS VARCHAR(10))+') : '+

    --                             '                                                                                       ',100)+

    --                             ''+(CASE WHEN GrantAccessTo = 1 THEN 'YES' ELSE 'no' END) FROM @ProxySubSystems WHERE SubSystem_Id = @SubSystem_Id_Current);

    --IF(@Message IS NOT NULL)

    --BEGIN  

    --  PRINT @Message

    --END

    SET @SubSystem_Id_Current = @SubSystem_Id_Current+1;

  END

  SET @Message = '';

  PRINT @Message



  BEGIN TRY

  

    EXEC msdb.dbo.sp_grant_login_to_proxy @proxy_name=@ProxyName, @login_name=N'##MS_PolicyEventProcessingLogin##'



  END TRY

  begin CATCH

    PRINT ''

  END CATCH



  BEGIN TRY

  

    EXEC msdb.dbo.sp_grant_login_to_proxy @proxy_name=@ProxyName, @login_name=N'##MS_PolicyTsqlExecutionLogin##'



  END TRY

  begin CATCH

    PRINT ''

  END catch



  SET NOCOUNT OFF



END TRY

BEGIN CATCH

  DECLARE @ErrorMessage VARCHAR(MAX) = 'ERROR: '+ERROR_MESSAGE();

  PRINT '';

  PRINT @ErrorMessage;

  RAISERROR(@ErrorMessage,16,1);

END CATCH







DECLARE @DB_USers TABLE

(DBName sysname, UserName sysname, LoginType sysname, AssociatedRole varchar(max),create_date datetime,modify_date datetime)

 

INSERT @DB_USers

EXEC sp_MSforeachdb

 

'

use [?]

SELECT ''?'' AS DB_Name,

case prin.name when ''dbo'' then prin.name + '' (''+ (select SUSER_SNAME(owner_sid) from master.sys.databases where name =''?'') + '')'' else prin.name end AS UserName,

prin.type_desc AS LoginType,

isnull(USER_NAME(mem.role_principal_id),'''') AS AssociatedRole ,create_date,modify_date

FROM sys.database_principals prin

LEFT OUTER JOIN sys.database_role_members mem ON prin.principal_id=mem.member_principal_id

WHERE prin.sid IS NOT NULL and prin.sid NOT IN (0x00) and

prin.is_fixed_role <> 1 AND prin.name NOT LIKE ''##%'''

 

SELECT

dbname,username ,logintype ,create_date ,modify_date ,

STUFF( 

(

SELECT ',' + CONVERT(VARCHAR(500),associatedrole)

FROM @DB_USers user2

WHERE

user1.DBName=user2.DBName AND user1.UserName=user2.UserName

FOR XML PATH('')

) 

,1,1,'') AS Permissions_user

FROM @DB_USers user1

GROUP BY

dbname,username ,logintype ,create_date ,modify_date

ORDER BY DBName,username



########################################



What is consuming the CPU on SQL Server 



########################################



WITH DB_CPU_Statistics

AS

(SELECT pa.DatabaseID, DB_NAME(pa.DatabaseID) AS [Database Name], SUM(qs.total_worker_time/1000) AS [CPU_Time_Ms] FROM sys.dm_exec_query_stats AS qs WITH (NOLOCK)

CROSS APPLY (SELECT CONVERT(INT, value) AS [DatabaseID] FROM sys.dm_exec_plan_attributes(qs.plan_handle)

WHERE attribute = N'dbid') AS pa

GROUP BY DatabaseID)

SELECT ROW_NUMBER() OVER(ORDER BY [CPU_Time_Ms] DESC) AS [CPU Ranking],

[Database Name], [CPU_Time_Ms] AS [CPU Time (ms)],

CAST([CPU_Time_Ms] * 1.0 / SUM([CPU_Time_Ms]) OVER() * 100.0 AS DECIMAL(5, 2)) AS [CPU Percent] FROM DB_CPU_Statistics

WHERE DatabaseID <> 32767 -- ResourceDB

ORDER BY [CPU Ranking] OPTION (RECOMPILE);







=======================

REMOVE OLD FILES- Powershell: Delete 

##############################

$paths=@(

'\\lcmm-sql01n1\f$'

'\\lcmm-sql01n2\f$'

)

foreach ($path in $paths){

Get-ChildItem -Path $path -Recurse | ?{($_.LastWriteTime -lt (get-date).AddDays(-3)) -and ($_.Extension -eq '.bak')} #| %{Remove-Item $_.FullName -Force}

Get-ChildItem -Path $path -Recurse | ?{($_.LastWriteTime -lt (get-date).AddHours(-24)) -and ($_.Extension -eq '.trn')}# | %{Remove-Item $_.FullName -Force}

}



#########################

== Grant Showplan permissions to a User ==

EXEC sp_MSforeachdb N'IF EXISTS

(

SELECT 1 FROM sys.databases WHERE name = "?"

AND Is_read_only <> 1

)

BEGIN

print "Use [?]; GRANT Showplan TO [DS\uolblah]"

END';

######################################################



== SQL Service Accounts ==

######################################################

-- This is a query to get the SQL server Service Accounts (SQL Service) SQL Agent



SELECT  DBA.servicename,

        DBA.startup_type_desc,

        DBA.status_desc,

        DBA.last_startup_time,

        DBA.service_account,

        DBA.is_clustered,

        DBA.cluster_nodename,

        DBA.filename,

        DBA.startup_type,

        DBA.status,

        DBA.process_id

FROM    sys.dm_server_services AS DBA;

########################################################################

TSQL - Files and Folders Structures

####################################

=======================================

##xp_cmdshell needs to be enabled ##

declare @files table (ID int IDENTITY, FileName varchar(100))

insert into @files execute xp_cmdshell 'dir G:\ /b'

select * from @files

###############################################################

==================================================================

##############################################

===========================

--ForFiles - Disk Space

===========================

forfiles -p "Y:" -s -m *.bak -d -2 -c "cmd /c del @path"

forfiles -p "X:\SQL Backups\DHS7C$SPDB1" -s -m *.trn -d -2 -c "cmd /c del @path"

forfiles -p "Y:" -s -m *.trn -d -3 -c "cmd /c del @path"



##############################################



##############################################

--Script out Database Mail Settings -- SQL Mail 



USE msdb

GO



Declare @TheResults varchar(max),

        @vbCrLf CHAR(2)

SET @vbCrLf = CHAR(13) + CHAR(10)        

SET @TheResults = '

use master

go

sp_configure ''show advanced options'',1

go

reconfigure with override

go

sp_configure ''Database Mail XPs'',1

--go

--sp_configure ''SQL Mail XPs'',0

go

reconfigure

go

'

SELECT @TheResults = @TheResults  + '

--#################################################################################################

-- BEGIN Mail Settings ' + p.name + '

--#################################################################################################

IF NOT EXISTS(SELECT * FROM msdb.dbo.sysmail_profile WHERE  name = ''' + p.name + ''') 

  BEGIN

    --CREATE Profile [' + p.name + ']

    EXECUTE msdb.dbo.sysmail_add_profile_sp

      @profile_name = ''' + p.name + ''',

      @description  = ''' + ISNULL(p.description,'') + ''';

  END --IF EXISTS profile

  '

  +

  '

  IF NOT EXISTS(SELECT * FROM msdb.dbo.sysmail_account WHERE  name = ''' + a.name + ''')

  BEGIN

    --CREATE Account [' + a.name + ']

    EXECUTE msdb.dbo.sysmail_add_account_sp

    @account_name            = ' + CASE WHEN a.name                IS NULL THEN ' NULL ' ELSE + '''' + a.name                  + '''' END + ',

    @email_address           = ' + CASE WHEN a.email_address       IS NULL THEN ' NULL ' ELSE + '''' + a.email_address         + '''' END + ',

    @display_name            = ' + CASE WHEN a.display_name        IS NULL THEN ' NULL ' ELSE + '''' + a.display_name          + '''' END + ',

    @replyto_address         = ' + CASE WHEN a.replyto_address     IS NULL THEN ' NULL ' ELSE + '''' + a.replyto_address       + '''' END + ',

    @description             = ' + CASE WHEN a.description         IS NULL THEN ' NULL ' ELSE + '''' + a.description           + '''' END + ',

    @mailserver_name         = ' + CASE WHEN s.servername          IS NULL THEN ' NULL ' ELSE + '''' + s.servername            + '''' END + ',

    @mailserver_type         = ' + CASE WHEN s.servertype          IS NULL THEN ' NULL ' ELSE + '''' + s.servertype            + '''' END + ',

    @port                    = ' + CASE WHEN s.port                IS NULL THEN ' NULL ' ELSE + '''' + CONVERT(VARCHAR,s.port) + '''' END + ',

    @username                = ' + CASE WHEN c.credential_identity IS NULL THEN ' NULL ' ELSE + '''' + c.credential_identity   + '''' END + ',

    @password                = ' + CASE WHEN c.credential_identity IS NULL THEN ' NULL ' ELSE + '''NotTheRealPassword''' END + ', 

    @use_default_credentials = ' + CASE WHEN s.use_default_credentials = 1 THEN ' 1 ' ELSE ' 0 ' END + ',

    @enable_ssl              = ' + CASE WHEN s.enable_ssl = 1              THEN ' 1 ' ELSE ' 0 ' END + ';

  END --IF EXISTS  account

  '

  + '

IF NOT EXISTS(SELECT *

              FROM msdb.dbo.sysmail_profileaccount pa

                INNER JOIN msdb.dbo.sysmail_profile p ON pa.profile_id = p.profile_id

                INNER JOIN msdb.dbo.sysmail_account a ON pa.account_id = a.account_id  

              WHERE p.name = ''' + p.name + '''

                AND a.name = ''' + a.name + ''') 

  BEGIN

    -- Associate Account [' + a.name + '] to Profile [' + p.name + ']

    EXECUTE msdb.dbo.sysmail_add_profileaccount_sp

      @profile_name = ''' + p.name + ''',

      @account_name = ''' + a.name + ''',

      @sequence_number = ' + CONVERT(VARCHAR,pa.sequence_number) + ' ;

  END --IF EXISTS associate accounts to profiles

--#################################################################################################

-- Drop Settings For ' + p.name + '

--#################################################################################################

/*

IF EXISTS(SELECT *

            FROM msdb.dbo.sysmail_profileaccount pa

              INNER JOIN msdb.dbo.sysmail_profile p ON pa.profile_id = p.profile_id

              INNER JOIN msdb.dbo.sysmail_account a ON pa.account_id = a.account_id  

            WHERE p.name = ''' + p.name + '''

              AND a.name = ''' + a.name + ''')

  BEGIN

    EXECUTE msdb.dbo.sysmail_delete_profileaccount_sp @profile_name = ''' + p.name + ''',@account_name = ''' + a.name + '''

  END 

IF EXISTS(SELECT * FROM msdb.dbo.sysmail_account WHERE  name = ''' + a.name + ''')

  BEGIN

    EXECUTE msdb.dbo.sysmail_delete_account_sp @account_name = ''' + a.name + '''

  END

IF EXISTS(SELECT * FROM msdb.dbo.sysmail_profile WHERE  name = ''' + p.name + ''') 

  BEGIN

    EXECUTE msdb.dbo.sysmail_delete_profile_sp @profile_name = ''' + p.name + '''

  END

*/

  ' 

FROM msdb.dbo.sysmail_profile p

INNER JOIN msdb.dbo.sysmail_profileaccount pa ON  p.profile_id = pa.profile_id

INNER JOIN msdb.dbo.sysmail_account a         ON pa.account_id = a.account_id 

LEFT OUTER JOIN msdb.dbo.sysmail_server s     ON a.account_id = s.account_id

LEFT OUTER JOIN sys.credentials c    ON s.credential_id = c.credential_id



   ;WITH E01(N) AS (SELECT 1 UNION ALL SELECT 1 UNION ALL  

                    SELECT 1 UNION ALL SELECT 1 UNION ALL  

                    SELECT 1 UNION ALL SELECT 1 UNION ALL  

                    SELECT 1 UNION ALL SELECT 1 UNION ALL  

                    SELECT 1 UNION ALL SELECT 1), --         10 or 10E01 rows  

         E02(N) AS (SELECT 1 FROM E01 a, E01 b),  --        100 or 10E02 rows  

         E04(N) AS (SELECT 1 FROM E02 a, E02 b),  --     10,000 or 10E04 rows  

         E08(N) AS (SELECT 1 FROM E04 a, E04 b),  --100,000,000 or 10E08 rows  

         --E16(N) AS (SELECT 1 FROM E08 a, E08 b),  --10E16 or more rows than you'll EVER need,  

         Tally(N) AS (SELECT ROW_NUMBER() OVER (ORDER BY N) FROM E08),  

       ItemSplit(  

                 ItemOrder,  

                 Item  

                ) as (  

                      SELECT N,  

                        SUBSTRING(@vbCrLf + @TheResults + @vbCrLf,N + DATALENGTH(@vbCrLf),CHARINDEX(@vbCrLf,@vbCrLf + @TheResults + @vbCrLf,N + DATALENGTH(@vbCrLf)) - N - DATALENGTH(@vbCrLf))  

                      FROM Tally  

                      WHERE N < DATALENGTH(@vbCrLf + @TheResults)  

                      --WHERE N < DATALENGTH(@vbCrLf + @INPUT) -- REMOVED added @vbCrLf  

                        AND SUBSTRING(@vbCrLf + @TheResults + @vbCrLf,N,DATALENGTH(@vbCrLf)) = @vbCrLf --Notice how we find the delimiter  

                     )  

  select  

    row_number() over (order by ItemOrder) as ItemID,  

    Item  

  from ItemSplit 



###################################################################################################################################################################################################







#########Create some test data################ --- Test Data



Create Database test1

go

Use test1

go

--create test table

CREATE TABLE dbo.TestTable2(

      Col1 nchar(4000) NOT NULL

    , Col2 nvarchar(MAX) NOT NULL

    );



--load 10000 rows (about 2.8GB)

WITH 

    t4 AS (SELECT n FROM (VALUES(0),(0),(0),(0)) t(n))

    ,t256 AS (SELECT 0 AS n FROM t4 AS a CROSS JOIN t4 AS b CROSS JOIN t4 AS c CROSS JOIN t4 AS d)

    ,t16M AS (SELECT ROW_NUMBER() OVER (ORDER BY (a.n)) AS num FROM t256 AS a CROSS JOIN t256 AS b CROSS JOIN t256 AS c)

INSERT INTO dbo.TestTable2 WITH(TABLOCKX) (Col1, Col2)

SELECT REPLICATE(N'X', 4000), REPLICATE(CAST('X' AS nvarchar(MAX)), 10000)

FROM t16M

WHERE num <= 600000;

GO



select count (*) from [dbo].[TestTable2]



==================

#######################################

USER SID's AD and WINDOWS

--=========================

--create a holding table in master for the SIDS

CREATE TABLE dbo.TinyNumbers(Number TINYINT PRIMARY KEY);

--insert running SID values from Master DB

INSERT dbo.TinyNumbers(Number) 

  SELECT TOP (256) ROW_NUMBER() OVER (ORDER BY number)-1 

  FROM master.dbo.spt_values;

  GO

--==========================

--Create a function that pulls in and converts the SIDS and the windows SIDS and the LOGIN SID present in AD 

CREATE FUNCTION dbo.GetWindowsSID

(

  @sid VARBINARY(85)

)

RETURNS TABLE

WITH SCHEMABINDING

AS

  RETURN 

  (

    SELECT ADsid = STUFF((SELECT '-' + part FROM 

    (

      SELECT Number = -1, part = 'S-' 

        + CONVERT(VARCHAR(30),CONVERT(TINYINT,CONVERT(VARBINARY(30),LEFT(@sid,1)))) 

        + '-' 

        + CONVERT(VARCHAR(30),CONVERT(INT,CONVERT(VARBINARY(30),SUBSTRING(@sid,3,6))))

      UNION ALL

      SELECT TOP ((LEN(@sid)-5)/4) Number, 

     part = CONVERT(VARCHAR(30),CONVERT(BIGINT,CONVERT(VARBINARY(30), 

  REVERSE(CONVERT(VARBINARY(30),SUBSTRING(@sid,9+Number*4,4)))))) 

      FROM dbo.TinyNumbers ORDER BY Number

    ) AS x ORDER BY Number

    FOR XML PATH(''), TYPE).value(N'.[1]','nvarchar(max)'),1,1,'')

  );

GO

--===================================

--create a View to present the data set

CREATE VIEW dbo.server_principal_sids

AS

  SELECT sp.name, sp.[sid], ad.ADsid, sp.type_desc

    FROM sys.server_principals AS sp

    CROSS APPLY dbo.GetWindowsSID(sp.[sid]) AS ad

    WHERE [type] IN ('U','G') 

    AND LEN([sid]) % 4 = 0;



       GO

--========================================

-- Query to get the SIDS from the Created View 

SELECT name,[sid],ADSid,type_desc FROM dbo.server_principal_sids;

###################################################################################

===============================================================



SQL Server SID MISMATCH (SIDS)

####################################

USE MSDB

GO

SELECT GETDATE() AS 'ExecutionTime'

GO

SELECT @@SERVERNAME AS 'SQLServerInstance'

GO

SELECT j.[name] AS 'JobName', 

Enabled = CASE WHEN j.Enabled = 0 THEN 'No'

ELSE 'Yes'

END,

l.[name] AS 'OwnerName'

FROM MSDB.dbo.sysjobs j

INNER JOIN Master.dbo.syslogins l

ON j.owner_sid = l.sid

ORDER BY j.[name] 

GO

#############################################################



=== SQL Connection by IP Address =====



-- Get a count of SQL connections by IP address

SELECT ec.client_net_address, es.[program_name], 

es.[host_name], es.login_name, 

COUNT(ec.session_id) AS [connection count] 

FROM sys.dm_exec_sessions AS es  

INNER JOIN sys.dm_exec_connections AS ec  

ON es.session_id = ec.session_id   

GROUP BY ec.client_net_address, es.[program_name], es.[host_name], es.login_name  

ORDER BY ec.client_net_address, es.[program_name];

====================================================================================

/*###############################################################################################*/ 



SSISDB_Catalog Permissions for a SQL Proxy 



==========================================

Linked Servers - List Accounts

==============================

/*###############################################################################################*/ 



SELECT ss.server_id 

          ,ss.name 

          ,'Server ' = Case ss.Server_id 

                            when 0 then 'Current Server' 

                            else 'Remote Server' 

                            end 

          ,ss.product 

          ,ss.provider 

          ,ss.catalog 

          ,'Local Login ' = case sl.uses_self_credential 

                            when 1 then 'Uses Self Credentials' 

                            else ssp.name 

                            end 

           ,'Remote Login Name' = sl.remote_name 

           ,'RPC Out Enabled'    = case ss.is_rpc_out_enabled 

                                   when 1 then 'True' 

                                   else 'False' 

                                   end 

           ,'Data Access Enabled' = case ss.is_data_access_enabled 

                                    when 1 then 'True' 

                                    else 'False' 

                                    end 

           ,ss.modify_date 

      FROM sys.Servers ss 

 LEFT JOIN sys.linked_logins sl 

        ON ss.server_id = sl.server_id 

 LEFT JOIN sys.server_principals ssp 

        ON ssp.principal_id = sl.local_principal_id



/*###############################################################################################*/ 





/* 

please note that any permissions changes we do any permissions that were currently there, [already set] 

The [Project Level Security] will not automatically inherit folder permissions we set going forward, 

So as a work around for 2012 SSIS the Projects must be Deleted then Redeployed.  */ 

/*###############################################################################################*/ 



/* STEP ONE CREATE THE CREDENTIAL */ 



USE [master]

GO

CREATE CREDENTIAL [SSIS_DEVL_Cred] WITH IDENTITY = N'DS\IT-TSD-CRM-DEV-ServiceAccount'

GO



/*###############################################################################################*/ 



/* STEP TWO CREATE THE PROXY ACCOUNT */



USE [msdb]

GO



/****** Object:  ProxyAccount [SSIS_Admin]    Script Date: 3/8/2016 2:16:38 PM ******/

EXEC msdb.dbo.sp_add_proxy @proxy_name=N'SSIS_DEVL_Prox',@credential_name=N'SSIS_DEVL_Cred', 

		@enabled=1

GO

EXEC msdb.dbo.sp_grant_proxy_to_subsystem @proxy_name=N'SSIS_DEVL_Prox', @subsystem_id=2

GO

EXEC msdb.dbo.sp_grant_proxy_to_subsystem @proxy_name=N'SSIS_DEVL_Prox', @subsystem_id=10

GO

EXEC msdb.dbo.sp_grant_proxy_to_subsystem @proxy_name=N'SSIS_DEVL_Prox', @subsystem_id=9

GO

EXEC msdb.dbo.sp_grant_proxy_to_subsystem @proxy_name=N'SSIS_DEVL_Prox', @subsystem_id=3

GO

EXEC msdb.dbo.sp_grant_proxy_to_subsystem @proxy_name=N'SSIS_DEVL_Prox', @subsystem_id=12

GO

EXEC msdb.dbo.sp_grant_proxy_to_subsystem @proxy_name=N'SSIS_DEVL_Prox', @subsystem_id=11

GO

EXEC msdb.dbo.sp_grant_login_to_proxy @proxy_name=N'SSIS_DEVL_Prox', @login_name=N'##MS_PolicyEventProcessingLogin##'

GO

EXEC msdb.dbo.sp_grant_login_to_proxy @proxy_name=N'SSIS_DEVL_Prox', @login_name=N'##MS_PolicyTsqlExecutionLogin##'

GO



/*###############################################################################################*/ 



/*  SSISDB CATALOG PERMISSIONS CHECK - USE THIS TO KEEP CHECKING WHAT HAS CHANGED*/ 



USE [SSISDB]

GO

SET ANSI_NULLS ON

GO

SET QUOTED_IDENTIFIER ON

GO

create table #Permisiontypes(

id smallint,

description nvarchar(50)

)

 

insert into #Permisiontypes values

(1,'READ'),

(2,'MODIFY'),

(3,'EXECUTE'),

(4,'MANAGE_PERMISSIONS'),

(100,'CREATE_OBJECTS'),

(101,'READ_OBJECTS'),

(102,'MODIFY_OBJECTS'),

(103,'EXECUTE_OBJECTS'),

(104,'MANAGE_OBJECT_PERMISSIONS')



/*###############################################################################################*/ 



SELECT     [Object] =  'Folder',

Foldername = fold.name,

Environmentname = NULL,

[permission_description] = #Permisiontypes.description,

Principals.Name,

[is_deny]

FROM       [internal].[object_permissions] ObjPerm

join sys.server_principals Principals

on ObjPerm.sid = Principals.sid

join #Permisiontypes

on ObjPerm.permission_type = #Permisiontypes.id

join internal.folders fold

on fold.folder_id = ObjPerm.object_id

where object_type = 1

union all

SELECT     [Object] =  'Environment',

Foldername = fold.name,

Environmentname = env.name,          

[permission_description] = #Permisiontypes.description,

Principals.Name,

[is_deny]

FROM       [internal].[object_permissions] ObjPerm

join sys.server_principals Principals

on ObjPerm.sid = Principals.sid

join #Permisiontypes

on ObjPerm.permission_type = #Permisiontypes.id

join  [catalog].[environments] env

on ObjPerm.object_id = env.environment_id

join catalog.folders fold

on env.folder_id = fold.folder_id

where object_type = 3

order by Object desc,Foldername,

Principals.name,

permission_description

--drop table #Permisiontypes



/*###############################################################################################*/ 



/* STEP THREE SQL AGENT OPERATOR ROLE SETUP */



USE [msdb]

GO

CREATE USER [DS\NEW_Account] FOR LOGIN [DS\NEW_Account]

GO

USE [msdb]

GO

ALTER ROLE [SQLAgentOperatorRole] ADD MEMBER [DS\NEW_Account]

GO



/*###############################################################################################*/ 













-- SQL Server Always On --

--This code is for checking which node you are on then run a Job or not SQL Agent Job--





if (select

        ars.role_desc

    from sys.dm_hadr_availability_replica_states ars

    inner join sys.availability_groups ag

    on ars.group_id = ag.group_id

    where ag.name = 'LCMM_SQL01_Group'

    and ars.is_local = 1) = 'PRIMARY'

BEGIN

 	USE [Mediasite7Site]

	DECLARE @RC int

	EXECUTE @RC = [dbo].[SP_MediaSite7Site_Permissions_Fix] 

		

END

	

=======================================================================



-- creating a SQL backup with todays date in the filename --

===============================================================





DECLARE @MyFileName varchar(200)

SELECT @MyFileName='\\ServerToSave\Path\MyDB_' + REPLACE(convert(nvarchar(20),GetDate(),120),':','-') + '.bak'

BACKUP DATABASE [myDB] TO DISK=@MyFileName ...





==========================================================================

Smashing large SQL server Logfiles when in a Mirror - Truncate Log *** ONLY USE IN AN EMERGENCY**** Truncate Log

============================================================================



BACKUP LOG myDatabaseName TO DISK=’NUL:’ - Old Dos Command 



---------------------------------------------------------------

--sp_who2 --

--Reading the and filtering the results into a #temp table

==========================================================



CREATE TABLE #sp_who2 (SPID INT,Status VARCHAR(255),

      Login  VARCHAR(255),HostName  VARCHAR(255), 

      BlkBy  VARCHAR(255),DBName  VARCHAR(255), 

      Command VARCHAR(255),CPUTime INT, 

      DiskIO INT,LastBatch VARCHAR(255), 

      ProgramName VARCHAR(255),SPID2 INT, 

      REQUESTID INT) 

INSERT INTO #sp_who2 EXEC sp_who2

SELECT      * 

FROM        #sp_who2

-- Add any filtering of the results here :

WHERE       DBName <> 'master'

-- Add any sorting of the results here :

ORDER BY    DBName ASC

 

DROP TABLE #sp_who2



###### LogSpace #########



Use myDatabaseName - LogSpace Used

GO



SELECT name ,size/128.0 – CAST(FILEPROPERTY(name, ‘SpaceUsed’) AS int)/128.0 AS AvailableSpaceInMB

FROM sys.database_files;



====================



SSRS - Find all Shared Datasources (ReportServer)

--------------------------------------------------



;WITH XMLNAMESPACES  -- XML namespace def must be the first in with clause. 

    (DEFAULT 'http://schemas.microsoft.com/sqlserver/reporting/2006/03/reportdatasource' 

            ,'http://schemas.microsoft.com/SQLServer/reporting/reportdesigner' 

     AS rd) 

,SDS AS 

    (SELECT SDS.name AS SharedDsName 

           ,SDS.[Path] 

           ,CONVERT(xml, CONVERT(varbinary(max), content)) AS DEF 

     FROM dbo.[Catalog] AS SDS 

     WHERE SDS.Type = 5)     -- 5 = Shared Datasource 

 

SELECT CON.[Path] 

      ,CON.SharedDsName 

      ,CON.ConnString 

FROM 

    (SELECT SDS.[Path] 

           ,SDS.SharedDsName 

           ,DSN.value('ConnectString[1]', 'varchar(150)') AS ConnString 

     FROM SDS 

          CROSS APPLY  

          SDS.DEF.nodes('/DataSourceDefinition') AS R(DSN) 

     ) AS CON 

-- Optional filter: 

-- WHERE CON.ConnString LIKE '%Initial Catalog%=%TFS%' 

ORDER BY CON.[Path] 

        ,CON.SharedDsName;

==============================================================================





Obscuring Data Function.

-------------------------



--A view to give you Random Values

CREATE VIEW dbo.random(value) AS SELECT RAND();



GO



--Randomization Procedure

CREATE FUNCTION dbo.fnRandomizedText (

@OldValue AS VARCHAR(MAX)

)RETURNS VARCHAR(MAX)



BEGIN



  DECLARE @NewValue AS VARCHAR(MAX)

  DECLARE @nCount AS INT

  DECLARE @cCurrent AS CHAR(1)

  DECLARE @cScrambled AS CHAR(1)

  DECLARE @Random AS REAL

 

  SET @NewValue = ''

  SET @nCount = 0

   WHILE (@nCount <= LEN(@OldValue))

  BEGIN

    SELECT @Random = value FROM random

    SET @cCurrent = SUBSTRING(@OldValue, @nCount, 1)

     IF ASCII(@cCurrent) BETWEEN ASCII('a') AND ASCII('z')

       SET @cScrambled = CHAR(ROUND(((ASCII('z') - ASCII('a') - 1) * @Random + ASCII('a')), 0))

    ELSE IF ASCII(@cCurrent) BETWEEN ASCII('A') AND ASCII('Z')

       SET @cScrambled = CHAR(ROUND(((ASCII('Z') - ASCII('A') - 1) * @Random + ASCII('A')), 0))

    ELSE IF ASCII(@cCurrent) BETWEEN ASCII('0') AND ASCII('9')

       SET @cScrambled = CHAR(ROUND(((ASCII('9') - ASCII('0') - 1) * @Random + ASCII('0')), 0))

    ELSE

       SET @cScrambled = @cCurrent



    SET @NewValue = @NewValue + @cScrambled

    SET @nCount = @nCount + 1



  END

   RETURN LTRIM(RTRIM(@NewValue))

END

GO 

-------------------------------------------------



--With this Function, you can update your tables just like this.



UPDATE dbo.[User] SET username = dbo.fnRandomizedText(username)  , email = dbo.fnRandomizedText(email)





==================

Accounts Audit SQL 

==================



USE master 

GO 

SET nocount ON 



-- Get all roles 

CREATE TABLE #temp_srvrole  

(ServerRole VARCHAR(128), Description VARCHAR(128)) 

INSERT INTO #temp_srvrole 

EXEC sp_helpsrvrole 



-- sp_help syslogins 

CREATE TABLE #temp_memberrole  

(ServerRole VARCHAR(128),  

MemberName VARCHAR(265),  

MemberSID VARCHAR(300)) 



DECLARE @ServerRole VARCHAR(128) 



DECLARE srv_role CURSOR FAST_FORWARD FOR  

SELECT ServerRole FROM #temp_srvrole 

OPEN srv_role 

FETCH NEXT FROM srv_role INTO @ServerRole 



WHILE @@FETCH_STATUS = 0 

BEGIN 

INSERT INTO #temp_memberrole 

EXEC sp_helpsrvrolemember @ServerRole 

FETCH NEXT FROM srv_role INTO @ServerRole 

END 



CLOSE srv_role 

DEALLOCATE srv_role 



SELECT ServerRole, MemberName FROM #temp_memberrole 



-- IF BUILTIN\Administrators is exist and sysadmin 

IF EXISTS(SELECT *FROM #temp_memberrole  

WHERE MemberName = 'BUILTIN\Administrators'  

AND ServerRole = 'sysadmin' ) 

BEGIN 

CREATE TABLE #temp_localadmin (output VARCHAR(8000)) 

INSERT INTO #temp_localadmin 

EXEC xp_cmdshell 'net localgroup administrators' 



SELECT output AS local_administrator  

FROM #temp_localadmin 

WHERE output LIKE '%\%' 

DROP TABLE #temp_localadmin 

END 



DROP TABLE #temp_srvrole 

DROP TABLE #temp_memberrole 



-- Get individual Logins 

SELECT name, 'Individual NT Login' LoginType 

FROM syslogins 

WHERE isntgroup = 0 AND isntname = 1  

UNION 

SELECT name, 'Individual SQL Login' LoginType 

FROM syslogins 

WHERE isntgroup = 0 AND isntname = 0  

UNION ALL 

-- Get Group logins 

SELECT name,'NT Group Login' LoginType 

FROM syslogins 

WHERE isntgroup = 1  





-- get group list 

-- EXEC xp_cmdshell 'net group "AnalyticsDev" /domain' 

CREATE TABLE #temp_groupadmin  

(output VARCHAR(8000)) 

CREATE TABLE #temp_groupadmin2  

(groupName VARCHAR(256), groupMember VARCHAR(1000)) 

DECLARE @grpname VARCHAR(128) 

DECLARE @sqlcmd VARCHAR(1000) 



DECLARE grp_role CURSOR FAST_FORWARD FOR  

SELECT REPLACE(name,'US\','')  

FROM syslogins  

WHERE isntgroup = 1 AND name LIKE 'US\%' 



OPEN grp_role 

FETCH NEXT FROM grp_role INTO @grpname 



WHILE @@FETCH_STATUS = 0 

BEGIN 



SET @sqlcmd = 'net group "' + @grpname + '" /domain' 

TRUNCATE TABLE #temp_groupadmin 



PRINT @sqlcmd  

INSERT INTO #temp_groupadmin 

EXEC xp_cmdshell @sqlcmd 



SET ROWCOUNT 8 

DELETE FROM #temp_groupadmin 



SET ROWCOUNT 0 



INSERT INTO #temp_groupadmin2 

SELECT @grpname, output FROM #temp_groupadmin 

WHERE output NOT LIKE ('%The command completed successfully%') 



FETCH NEXT FROM grp_role INTO @grpname 

END 





CLOSE grp_role 

DEALLOCATE grp_role 



SELECT * FROM #temp_groupadmin2 



DROP TABLE #temp_groupadmin 

DROP TABLE #temp_groupadmin2 







PRINT 'EXEC sp_validatelogins ' 

PRINT '----------------------------------------------' 

EXEC sp_validatelogins 

PRINT '' 





-- Get all the Database Rols for that specIFic members 

CREATE TABLE #temp_rolemember  

(DbRole VARCHAR(128),MemberName VARCHAR(128),MemberSID VARCHAR(1000)) 

CREATE TABLE #temp_rolemember_final  

(DbName VARCHAR(100), DbRole VARCHAR(128),MemberName VARCHAR(128)) 



DECLARE @dbname VARCHAR(128) 

DECLARE @sqlcmd2 VARCHAR(1000) 



DECLARE grp_role CURSOR FOR  

SELECT name FROM sysdatabases 

WHERE name NOT IN ('tempdb')  

AND DATABASEPROPERTYEX(name, 'Status') = 'ONLINE'  





OPEN grp_role 

FETCH NEXT FROM grp_role INTO @dbname 



WHILE @@FETCH_STATUS = 0 

BEGIN 



TRUNCATE TABLE #temp_rolemember  

SET @sqlcmd2 = 'EXEC [' + @dbname + ']..sp_helprolemember' 



PRINT @sqlcmd2  

INSERT INTO #temp_rolemember 

EXECUTE(@sqlcmd2) 



INSERT INTO #temp_rolemember_final 

SELECT @dbname AS DbName, DbRole, MemberName 

FROM #temp_rolemember 



FETCH NEXT FROM grp_role INTO @dbname 

END 





CLOSE grp_role 

DEALLOCATE grp_role 



SELECT * FROM #temp_rolemember_final 



DROP TABLE #temp_rolemember 

DROP TABLE #temp_rolemember_final 









=====================================================

-- Granting SQL Object Permissions

=====================================================



GRANT SELECT ON [dbo].[vw_EQMS] TO [DS\zz_eqms_ldap]

----------------------------------------------------



SELECT

    USER_NAME(grantee_principal_id) AS 'User'

  , state_desc AS 'Permission'

  , permission_name AS 'Action'

  , CASE class

      WHEN 0 THEN 'Database::' + DB_NAME()

      WHEN 1 THEN OBJECT_NAME(major_id)

      WHEN 3 THEN 'Schema::' + SCHEMA_NAME(major_id) END AS 'Securable'

FROM sys.database_permissions dp

WHERE class IN (0, 1, 3)

AND minor_id = 0 And USER_NAME(grantee_principal_id) = 'DS\zz_eqms_ldap';









---- Suspect Databases---- 

============================



USE DATABASE 

BLAH; 



EXEC sp_resetstatus 'BLAH';



ALTER DATABASE BLAH

SET EMERGENCY; 



DBCC CHECKDB ('BLAH');



ALTER DATABASE BLAH SET SINGLE_USER WITH ROLLBACK IMMEDIATE;



DBCC CHECKDB ('BLAH', REPAIR_ALLOW_DATA_LOSS);



ALTER DATABASE [BLAH] SET MULTI_USER;





========================



--HA (Always On) SSISDB 2012

==============================



--Create a database to store the HADR status and the encrypted SSISDB password

CREATE DATABASE [SSIS_Failover]



USE SSIS_Failover;

CREATE TABLE [dbo].[replica_role](

[replica_role] [tinyint] NULL,

[ssisdb_pwd] [varbinary](128) NULL

)

INSERT INTO [dbo].[replica_role] ([replica_role]) (

    SELECT [role] 

    FROM sys.dm_hadr_availability_replica_states

    WHERE is_local = 1

);



--CREATE A MASTER KEY WITH THE SSISDB PASSWORD

IF NOT EXISTS 

(SELECT * FROM sys.symmetric_keys WHERE symmetric_key_id = 101)

CREATE MASTER KEY ENCRYPTION BY 

PASSWORD = '**********' -- Your SSIS Catalog password

GO

 

--CREATE THE CERTIFICATE THAT WILL BE USED TO ENCRYPT THE PASSWORD 

CREATE CERTIFICATE ssisdb_cert

WITH SUBJECT = 'SSISDB PWD';

GO



--CREATE THE SYMMETRIC KEY 

CREATE SYMMETRIC KEY ssisdb_key

WITH ALGORITHM = AES_256

ENCRYPTION BY CERTIFICATE ssisdb_cert;

GO

 

-- OPEN THE SYMMETRIC KEY WITH THE CERTIFICATE

OPEN SYMMETRIC KEY ssisdb_key

DECRYPTION BY CERTIFICATE ssisdb_cert;

 

--USE THE KEY TO ENCRYPT THE PASSWORD AND STORE IT IN THE DATABASE

UPDATE dbo.replica_role

SET ssisdb_pwd = EncryptByKey(Key_GUID('ssisdb_key'), N'**********'); --Enter your SSIS Catalog password

GO





---*** MANUAL CHECKS ***

-- CHECK THAT THE PASSWORD HAS BEEN STORED IN THE DATABASE

SELECT ssisdb_pwd FROM [SSIS_Failover].dbo.replica_role; --This should return a hashed password



-- CHECK THAT THE PASSWORD CAN BE DECRYPTED

USE SSIS_Failover;

OPEN SYMMETRIC KEY ssisdb_key DECRYPTION BY CERTIFICATE ssisdb_cert; 

DECLARE @pwd NVARCHAR(MAX);

SET @pwd = (SELECT TOP 1 CONVERT(NVARCHAR,DecryptByKey(ssisdb_pwd)) FROM dbo.replica_role);

PRINT @pwd -- this should return the actual password



===========================================================================================



---AGENT Jobs--- 



--THIS JOB SHOULD BE SCHEDULED TO RUN ONCE EVERY MINUTE ON EACH SQL REPLICA NODE

-- Also the Owner of this Job Needs to be [sa] 



USE SSIS_Failover;



DECLARE @last_role TINYINT;

SET @last_role = (

   SELECT TOP 1 [replica_role]

   FROM [dbo].[replica_role]

);

 

DECLARE @current_role TINYINT;

SET @current_role = (

   SELECT ROLE 

   FROM sys.dm_hadr_availability_replica_states 

   WHERE is_local = 1

);



IF (@last_role = 2 AND @current_role = 1)

 

BEGIN

	PRINT 'This node is now PRIMARY'

	USE SSIS_Failover;

	OPEN SYMMETRIC KEY ssisdb_key DECRYPTION BY CERTIFICATE ssisdb_cert; 

	DECLARE @pwd NVARCHAR(MAX);

	SET @pwd = (SELECT TOP 1 CONVERT(NVARCHAR,DecryptByKey(ssisdb_pwd)) FROM dbo.replica_role);



	DECLARE @sqlString NVARCHAR(1024);

	SET @sqlString = 'OPEN MASTER KEY DECRYPTION BY PASSWORD = ''' + @pwd +'''';

	USE SSISDB

	EXECUTE sp_executesql @sqlString;

	ALTER MASTER KEY ADD ENCRYPTION BY SERVICE MASTER KEY

	PRINT 'Master key RE-ENCRYPTED'

	USE SSIS_Failover;

	UPDATE dbo.[replica_role] SET [replica_role] = @current_role;

	PRINT 'Replica state written to SSIS_Failover'

END

ELSE IF (@last_role = 1 AND @current_role = 2)

BEGIN

	USE SSIS_Failover;

	UPDATE dbo.[replica_role] SET [replica_role] = @current_role;

	PRINT 'This node is now SECONDARY'

	PRINT 'Replica state written to SSIS_Failover'

END

ELSE IF (@last_role = @current_role)

BEGIN

	PRINT 'Replica state unchanged. NO ACTION TAKEN'

END



======================================================================================================





============ Network Tools SQL Server Configuration Manager===========================================



NETWORK - (SQL Port Connection Error Trapping)

======================================================================================================





-- netstat -a | findstr SYN





C:\Users\srvrk>netstat -a | findstr SYN

  TCP    129.11.128.223:52119   crmsql-tst01n2:ms-sql-s  SYN_SENT



C:\Users\srvrk>netstat -a | findstr SYN



List Database Files

--------------------



SELECT

   DB_NAME(database_id), physical_name

FROM

   sys.master_files



================================================





PCexec (ensuring you have Pcexec installed)



PsExec -s -i "C:\Program Files (x86)\Microsoft SQL Server\110\Tools\Binn\ManagementStudio\Ssms.exe"





======================================================



Space - Backups - Powershell SQL 



$paths=@(

'\\lcmm-sql01n1\f$'

'\\lcmm-sql01n2\f$'

)

foreach ($path in $paths){

Get-ChildItem -Path $path -Recurse | ?{($_.LastWriteTime -lt (get-date).AddDays(-3)) -and ($_.Extension -eq '.bak')} #| %{Remove-Item $_.FullName -Force}

Get-ChildItem -Path $path -Recurse | ?{($_.LastWriteTime -lt (get-date).AddHours(-24)) -and ($_.Extension -eq '.trn')}# | %{Remove-Item $_.FullName -Force}

}



======================================================





-------------------

-- Trace --



===================

-- MEMORY CONFIG-- MAX MIN 

--------------------

====================



IF OBJECT_ID('tempdb..#mem') IS NOT NULL DROP TABLE #mem

GO



DECLARE 

@memInMachine DECIMAL(9,2)

,@memOsBase DECIMAL(9,2)

,@memOs4_16GB DECIMAL(9,2)

,@memOsOver_16GB DECIMAL(9,2)

,@memOsTot DECIMAL(9,2)

,@memForSql DECIMAL(9,2)

,@CurrentMem DECIMAL(9,2)

,@sql VARCHAR(1000)



CREATE TABLE #mem(mem DECIMAL(9,2))



--Get current mem setting----------------------------------------------------------------------------------------------

SET @CurrentMem = (SELECT CAST(value AS INT)/1024. FROM sys.configurations WHERE name = 'max server memory (MB)')



--Get memory in machine------------------------------------------------------------------------------------------------

IF CAST(LEFT(CAST(SERVERPROPERTY('ResourceVersion') AS VARCHAR(20)), 1) AS INT) = 9

  SET @sql = 'SELECT physical_memory_in_bytes/(1024*1024*1024.) FROM sys.dm_os_sys_info'

ELSE 

   IF CAST(LEFT(CAST(SERVERPROPERTY('ResourceVersion') AS VARCHAR(20)), 2) AS INT) >= 11

     SET @sql = 'SELECT physical_memory_kb/(1024*1024.) FROM sys.dm_os_sys_info'

   ELSE

     SET @sql = 'SELECT physical_memory_in_bytes/(1024*1024*1024.) FROM sys.dm_os_sys_info'



SET @sql = 'DECLARE @mem decimal(9,2) SET @mem = (' + @sql + ') INSERT INTO #mem(mem) VALUES(@mem)'

PRINT @sql

EXEC(@sql)

SET @memInMachine = (SELECT MAX(mem) FROM #mem)



--Calculate recommended memory setting---------------------------------------------------------------------------------

SET @memOsBase = 1



SET @memOs4_16GB = 

  CASE 

    WHEN @memInMachine <= 4 THEN 0

   WHEN @memInMachine > 4 AND @memInMachine <= 16 THEN (@memInMachine - 4) / 4

    WHEN @memInMachine >= 16 THEN 3

  END



SET @memOsOver_16GB = 

  CASE 

    WHEN @memInMachine <= 16 THEN 0

   ELSE (@memInMachine - 16) / 8

  END



SET @memOsTot = @memOsBase + @memOs4_16GB + @memOsOver_16GB

SET @memForSql = @memInMachine - @memOsTot



--Output findings------------------------------------------------------------------------------------------------------

SELECT

@CurrentMem AS CurrentMemConfig

, @memInMachine AS MemInMachine

, @memOsTot AS MemForOS

, @memForSql AS memForSql

,'EXEC sp_configure ''max server memory'', ' + CAST(CAST(@memForSql * 1024 AS INT) AS VARCHAR(10)) + ' RECONFIGURE' AS CommandToExecute

,'Assumes dedicated instance. Only use the value after you verify it is reasonable.' AS Comment



====================================



Change DB Owner



 SELECT 'ALTER AUTHORIZATION ON DATABASE::' + QUOTENAME(name) + ' TO [sa];' 

 from sys.databases

     where name not in ('master', 'model', 'tempdb')



================================================

-----------------------------------------------------------------------------------------------------------------------





-- Find Current Trace ID --



SELECT * FROM fn_trace_getinfo(default);



========================================

--KILL Connections - to a Database



-- Create the sql to kill the active database connections  

declare @execSql varchar(1000), @databaseName varchar(100)  

-- Set the database name for which to kill the connections  

set @databaseName = 'DatabaseName'  



set @execSql = ''   

select  @execSql = @execSql + 'kill ' + convert(char(10), spid) + ' '  

from    master.dbo.sysprocesses  

where   db_name(dbid) = @databaseName  

     and  

     DBID <> 0  

     and  

     spid <> @@spid  

exec(@execSql)

GO



================================================================



------------------

-- Change Jobowner to 'sa'

===================================

DECLARE @name_holder VARCHAR(1000)

DECLARE sa_DBA CURSOR

FOR

SELECT [name]  FROM msdb..sysjobs 

OPEN sa_DBA

FETCH NEXT FROM sa_DBA INTO @name_holder

WHILE (@@FETCH_STATUS <> -1)

BEGIN

exec msdb..sp_update_job

        @job_name = @name_holder,

        @owner_login_name = 'sa'

FETCH NEXT FROM sa_DBA INTO @name_holder

END 

CLOSE sa_DBA

DEALLOCATE sa_DBA

--Changes the owner of the jobs to sa 



======================================

SELECT INTO --

===============



Execute the following T-SQL sample scripts in Microsoft SSMS Query Editor to demonstrate how to apply SELECT INTO to create empty / populated, permanent / temporary tables from other tables, views and queries. Frequent use is to create a backup of a table.



SELECT INTO operation is minimally logged, therefore it is VERY FAST! 

INSERT SELECT requires prerequisites for minimal logging.



-- SQL Server SELECT INTO - sql server select into new table - INTO clause 

-- Create a populated copy of the product table in tempdb 

SELECT * INTO tempdb.dbo.Product FROM AdventureWorks2008.Production.Product

-- (504 row(s) affected)



-- SELECT all persons into new table with last name starting with 'A'

SELECT ID=BusinessEntityID, FullName=FirstName + ' '+ LastName

INTO ListA

FROM AdventureWorks2008.Person.Person WHERE LEFT(LastName,1) = 'A'

------------



-- SQL select into table create - sql select into syntax - sql create table select

-- Create table from select sql server - sql select into statement

-- Select into sql server - select into temp table - create table as select

-- Insert data from one table to another table in sql - sql select into table

USE AdventureWorks2008;

SELECT * INTO dbo.SalesOrderHeader FROM Sales.SalesOrderHeader WHERE Year(OrderDate)=2004

SELECT TOP (0) SalesOrderID, OrderDate INTO SOH FROM Sales.SalesOrderHeader

SELECT * INTO SOH FROM Sales.SalesOrderHeader

SELECT * INTO SOH1 FROM Sales.SalesOrderHeader WHERE YEAR(OrderDate)=2004

SELECT * INTO SOH2 FROM Sales.SalesOrderHeader ORDER BY SalesOrderID desc

SELECT SalesOrderID, OrderDate, SubTotal INTO SOH3 FROM Sales.SalesOrderHeader

-- SQL select into group by - transact sql group by - sql server select into table

SELECT [Year]=YEAR(OrderDate), Orders=COUNT(*) 

       INTO SOH4 FROM Sales.SalesOrderHeader GROUP BY YEAR(OrderDate)

SELECT *, [CreateDate]=getdate() INTO SOH5 FROM Sales.SalesOrderHeader

-- SQL Server select into temporary table - sql server select into temp table

SELECT TotalOrders = COUNT(*) INTO #TotalOrders FROM Sales.SalesOrderHeader

SELECT ProductID = CAST(ProductID as INT), ListPrice, Color

       INTO #ProdList FROM Production.Product ORDER BY ListPrice desc

SELECT Name=CONVERT(VARCHAR(45),NULL), Age=CONVERT(INT,NULL) INTO tempdb.dbo.Person

SELECT TOP (100) * INTO POH  FROM Purchasing.PurchaseOrderHeader ORDER BY NEWID()       

SELECT TOP (0) * INTO POH1 FROM Purchasing.PurchaseOrderHeader

SELECT * INTO #spwho FROM OPENQUERY (DELLSTAR,'exec sp_who') -- select into from sproc 

-- SQL select into from joined tables - sql join - sql server select into new table 

SELECT soh.SalesOrderID, OrderDate, OrderQty, ProductID INTO SalesOrder

FROM Sales.SalesOrderHeader soh

INNER JOIN Sales.SalesOrderDetail sod ON soh.SalesOrderID=sod.SalesOrderID



/* SELECT INTO creates a brand new permanent or temporary table and populates 

it with the result set, if any, of the SELECT query. The SELECT INTO 

statement can be used to combine data from one or more tables or views into 

one new table in the same or different database. It can also be used just to

create an empty table. The IDENTITY property will carry over to the new table, 

to prevent it see example further down.*/



-- SQL select into copy table - sql select into from table 

-- SQL select into table create - quick overview of select into create table

USE [AdventureWorks2008]; - Create table as select table

SELECT * INTO dbo.Location FROM Production.Location

/*

(1 row(s) affected) - 1 table is created

(14 row(s) affected) - table is populated with 14 rows

*/

 

-- Script out new table using Management Studio Object Explorer

-- IDENTITY property on LocationID is inherited - No indexes or constraints created

/* CREATE TABLE [dbo].[Location](

      [LocationID] [smallint] IDENTITY(1,1) NOT NULL,

      [Name] [dbo].[Name] NOT NULL,

      [CostRate] [smallmoney] NOT NULL,

      [Availability] [decimal](8, 2) NOT NULL,

      [ModifiedDate] [datetime] NOT NULL

) ON [PRIMARY] */

-- Cleanup - sql delete table 

DROP TABLE dbo.Location

------------



-- SQL Server select into variable

DECLARE @Price money, @Product varchar(32)

SELECT @Product=Name, @Price = ListPrice

FROM AdventureWorks2008.Production.Product

WHERE ProductID = 800

SELECT ProductName=@Product, ListPrice=@Price

/*    ProductName             ListPrice

      Road-550-W Yellow, 44   1120.49    */

------------



 

-- 1. Create an empty table with the same layout as the Sales.Currency table.

USE AdventureWorks;

-- Create an empty curreny table - SQL select into create table 

-- SQL create table with select into - Create table as select sql server

SELECT * INTO Sales.NewCurrency

FROM Sales.Currency

WHERE 1 > 2 -- Condition never fulfilled 

--(0 row(s) affected)

/* Equivalent code

 

CREATE TABLE [Sales].[NewCurrency](

      [CurrencyCode] [nchar](3) NOT NULL,

      [Name] [dbo].[Name] NOT NULL,

      [ModifiedDate] [datetime] NOT NULL

) ON [PRIMARY]

*/

 

SELECT * FROM Sales.NewCurrency

GO

-- (0 row(s) affected)

 

-- Add default for ModifiedDate

ALTER TABLE Sales.NewCurrency ADD CONSTRAINT

      DF_NewCurrency_ModifiedDate DEFAULT getdate() FOR ModifiedDate

GO

 

-- Transact sql populate table

INSERT Sales.NewCurrency (CurrencyCode, Name) VALUES ('USD', 'US Dollar')

INSERT Sales.NewCurrency (CurrencyCode, Name) VALUES ('EUR', 'EURO')

GO

 

-- SQL query table

SELECT * FROM Sales.NewCurrency

GO

/* 

CurrencyCode      Name        ModifiedDate

USD               US Dollar   2008-12-18 23:50:56.290

EUR               EURO        2008-12-18 23:52:00.193

*/

 

-- MSSQL delete table

DROP TABLE Sales.NewCurrency

------------ 

 

-- 2. SELECT INTO use in stored procedures.

 

-- SQL select into stored procedure - SELECT INTO SQL Server 

-- SQL create table from another table - SQL server create table as select

USE AdventureWorks2008;

GO

CREATE PROCEDURE sprocDailySales @Date date

AS

BEGIN

-- SELECT INTO temporary table - create table select mssql - select into temp table sql

      SELECT SalesOrderID

      INTO #SOH 

      FROM Sales.SalesOrderHeader

      WHERE OrderDate = @Date

 

      SELECT      [Date]=@Date,

                  TotalQty = SUM(OrderQty), 

                  TotalDollar = SUM(LineTotal)

      FROM #SOH

      INNER JOIN Sales.SalesOrderDetail sod

            ON #SOH.SalesOrderID = sod.SalesOrderID

END

GO

 

EXEC sprocDailySales '2004-02-02'

GO

/* Results

 

Date        TotalQty    TotalDollar

2004-02-02  148         49410.450000

*/

------------



-- 3. SELECT INTO new table from stored procedure execution.

 

-- SQL select into from stored procedure - SQL OPENROWSET statement 

-- Create table select sql server - sqlserver create table as select

SELECT * 

INTO #BOM

FROM OPENROWSET ( 'SQLOLEDB','SERVER=.;Trusted_Connection=yes',

'SET FMTONLY OFF EXEC AdventureWorks.dbo.uspGetBillOfMaterials 800, ''2004-02-01''');

GO

 

-- SELECT from temporary table

SELECT * FROM #BOM ORDER BY BOMLevel, ComponentDesc

GO

/* Partial results

 

ProductAssemblyID ComponentID ComponentDesc TotalQuantity StandardCost

800               952         Chain         1.00          8.9866

800               948         Front Brakes  1.00          47.286

800               945         Front Derailleur  1.00      40.6216

*/

DROP TABLE #BOM

------------ 

 

-- 4. Create empty table based on the Production.Product table. 

 

-- SQL create table as select 

-- Creating an empty table without inheriting the identity property

-- If no CONVERT, the identity property will be set for ProductID

SELECT TOP (0) ProductID=CONVERT(int, ProductID),

ProductName=Name, ListPrice, Color

INTO dbo.testProduct

FROM Production.Product

GO

 

/* Equivalent code:

 

CREATE TABLE [dbo].[testProduct](

      [ProductID] [int] NULL,

      [ProductName] [dbo].[Name] NOT NULL,

      [ListPrice] [money] NOT NULL,

      [Color] [nvarchar](15) NULL

) ON [PRIMARY]

*/

 

-- We can insert into ProductID due to identity off

INSERT testProduct VALUES (1001, 'Rocky Mountain Bike', 900.0, 'Blue')

GO

 

-- Delete table

DROP TABLE testProduct

------------ 

 

-- 5. Copy table, structure & content, with select into for test and development. 

 

USE tempdb;

-- SQL select * into table

-- SQL select into tempdb 

SELECT * INTO EPH FROM AdventureWorks.HumanResources.EmployeePayHistory

GO

-- SQL select from new table

SELECT EmployeeID, RateChangeDate

FROM EPH

WHERE RateChangeDate BETWEEN '19971101' AND '19980105'

GO

/* Results

 

EmployeeID  RateChangeDate

3     1997-12-12 00:00:00.000

4     1998-01-05 00:00:00.000

*/

-- SQL update select into table

UPDATE EPH SET RateChangeDate = '1998-01-05 00:00:01.000'

WHERE EmployeeID = 4 

  AND RateChangeDate = '19980105'

GO

 

-- SQL drop table

DROP TABLE tempdb.dbo.EPH

------------

 

-- 6. Create populated copy of Sales.SalesOrderHeader and empty it with TRUNCATE.



-- The following SELECT INTO query will create a populated table copy 

USE tempdb;

-- SQL SELECT INTO table

-- SQL Server CREATE TABLE as SELECT 

SELECT * INTO SOH 

FROM AdventureWorks.Sales.SalesOrderHeader

ORDER BY SalesOrderID

GO

-- (31465 row(s) affected)

 

-- Empty table by truncating

TRUNCATE TABLE SOH

GO

-- Command(s) completed successfully.

 

SELECT COUNT(*) FROM SOH

-- Result: 0

------------

 

-- 7. Create a temporary table with SELECT INTO based on Product table.



-- SQL create empty temporary table - SQL Server SELECT INTO

-- SQL select into temp table - sql server select into temp table

-- SQL sequential numbering - sql server identity

-- SQL sequential update - mapping non-sequential numbers to sequential numbers 

SELECT TOP (0) ID=identity(int,1,1), 

               ProductID=CAST(ProductID AS INT), 

               ListPrice, Color

INTO #Product

FROM Production.Product

GO

 

-- SQL insert select - populate table

-- SQL Server select into existing table 

INSERT INTO #Product (ProductID, ListPrice, Color)

SELECT TOP (5) ProductID, ListPrice, Color

FROM Production.Product

WHERE ListPrice > 0.0 and Color is not NULL

GO

 

-- SQL select from temp table

SELECT * FROM #Product

GO

/* Results

 

ID    ProductID   ListPrice   Color

1     680         1431.50     Black

2     706         1431.50     Red

3     707         34.99       Red

4     708         34.99       Black

5     709         9.50        White

*/

------------ 

 

-- 8. Create populated table with SELECT INTO from Person.Contact.



-- select into sql server

-- create new table and populate it in one query

-- SQL use

USE tempdb;

-- SQL top function

-- SQL newid - random sorting

-- SQL 3-parts reference 

-- SQL select random 5 rows 

SELECT      TOP(5)

            ContactID,

            FullName = FirstName+' '+LastName,

            Email=EmailAddress

INTO Person

FROM AdventureWorks.Person.Contact

WHERE EmailPromotion = 2

ORDER BY NEWID()

 

-- SQL select all columns

SELECT *

FROM Person

/* Results

 

ContactID   FullName          Email

4303        Luke Flores       luke1@adventure-works.com

8654        Danielle Stewart  danielle26@adventure-works.com

13340       Lori Ortega       lori22@adventure-works.com

8799        Gilbert Nath      gilbert38@adventure-works.com

5487        Austin Shan       austin28@adventure-works.com

*/

-- SQL drop table

DROP TABLE Person

GO

------------

-- 9. Copy table into a different database with SELECT INTO .



-- SQL copy table with select into

-- Create table as select sql server

-- Copy table from one database to another with select into

-- SQL add column to new table

USE tempdb;

 

SELECT *, CopyDate = GETDATE()

INTO Department

FROM AdventureWorks.HumanResources.Department

ORDER BY DepartmentID

GO

 

SELECT DepartmentID, Department=Name, CopyDate

FROM Department ORDER BY DepartmentID

GO

/* Partial results

 

DepartmentID            Department        CopyDate

1                       Engineering       2012-01-08 15:09:59.997

2                       Tool Design       2012-01-08 15:09:59.997

3                       Sales             2012-01-08 15:09:59.997

*/

 

-- SQL drop table 

DROP TABLE Department

GO

------------

 

-- 10. SELECT INTO create table; remap dates with UPDATE statement. 

 

USE tempdb; 

-- SQL Server select into  

SELECT TOP 100 * 

INTO PurchaseOrderHeader

FROM AdventureWorks.Purchasing.PurchaseOrderHeader 

ORDER BY NEWID()

GO 

 

-- SQL server create table as select

-- Remap order dates to recent dates

-- SQL multiple value assignment

DECLARE @OrderDate datetime 

SET @OrderDate = getdate() 

UPDATE PurchaseOrderHeader 

SET @OrderDate = OrderDate = dateadd(day,-1,@OrderDate) 

GO 

 

SELECT TOP (5) PurchaseOrderID, VendorID,OrderDate

FROM PurchaseOrderHeader 

GO 

/* Results

 

PurchaseOrderID   VendorID    OrderDate

2848              12          2012-01-08 10:07:27.663

91                80          2012-01-07 10:07:27.663

2788              37          2012-01-06 10:07:27.663

1538              69          2012-01-05 10:07:27.663

3687              72          2012-01-04 10:07:27.663

*/

 

-- SQL drop table

DROP TABLE tempdb.dbo.PurchaseOrderHeader

GO

----------

-- 11. SELECT INTO existing table workaround.



-- SQL select into existing table

USE tempdb;

-- First we create a table with select into 

-- SQL create table as select 

SELECT PurchaseOrderID = CAST (PurchaseOrderID AS INT), 

 RevisionNumber, [Status], EmployeeID, VendorID,

 ShipMethodID, OrderDate, ShipDate, SubTotal, TaxAmt, Freight, 

 TotalDue, ModifiedDate 

INTO POH 

FROM AdventureWorks.Purchasing.PurchaseOrderHeader

GO

 

-- Instead of select into, we do truncate first, then insert select

TRUNCATE TABLE POH;

-- SQL insert into select 

-- SQL select into existing table 

INSERT INTO POH

SELECT * FROM AdventureWorks.Purchasing.PurchaseOrderHeader

GO

 

-- SQL drop table

DROP TABLE tempdb.dbo.POH

GO

----------

-- 12. SELECT INTO table create from a complex query.



-- SQL select into from multiple tables

-- Create table with select into from complex query

USE AdventureWorks;

SELECT SalesStaff =C.LastName+', '+ C.FirstName 

, ZipCode = A.PostalCode

, TotalSales='$'+CONVERT(varchar, convert(money,SUM(SOD.LineTotal)),1)

, PercentOfTotal = CAST(100.0* SUM(SOD.LineTotal) / SUM(SUM(SOD.LineTotal))                

OVER (PARTITION BY 1, 2 ) AS NUMERIC (4,1)) 

INTO tempdb.dbo.SalesStaffReport

FROM Person.Contact C 

INNER JOIN Person.[Address] A 

      ON A.AddressID = C.ContactID

INNER JOIN Sales.SalesOrderHeader SOH 

      ON SOH.SalesPersonID = C.ContactID

INNER JOIN Sales.SalesOrderDetail SOD 

      ON SOD.SalesOrderID = SOH.SalesOrderID

WHERE TerritoryID IS NOT NULL 

GROUP BY C.FirstName, C.LastName, A.PostalCode, C.ContactID

ORDER BY SalesStaff, ZipCode

GO

-- SQL select random

SELECT TOP (5) * 

FROM tempdb.dbo.SalesStaffReport

ORDER BY NEWID()

GO

/* Results:

 

SalesStaff        ZipCode     TotalSales        PercentOfTotal

Esteves, Janeth   98055       $1,827,066.71     2.3

Elliott, Shannon  98027       $3,325,092.59     4.1

Elson, Jauna      98055       $6,427,005.55     8.0

Dusza, Maciej     98027       $9,293,903.00     11.5

Dyck, Shelley     98027       $10,367,007.43    12.9

*/

-- SQL drop table

DROP TABLE tempdb.dbo.SalesStaffReport

GO

---------- 

 

-- 13. SELECT INTO new table from system procedure execution.

 

-- SQL select into temporary table

-- SQL openrowset system procedure execution

SELECT * INTO #spwho

FROM OPENROWSET ( 'SQLOLEDB','SERVER=.;Trusted_Connection=yes',

'SET FMTONLY OFF EXEC sp_who');

GO

SELECT * FROM #spwho

GO

/* Partial results

 

spid  ecid  status            loginame    hostname    blk

1     0     background        sa                      0    

2     0     background        sa                      0    

3     0     suspended         sa                      0    

*/

 

-- SQL select into create temporary table

-- SQL openquery system procedure execution

SELECT DB=DB_NAME(dbid),* INTO #splock 

FROM OPENQUERY(DELLSTAR, 'EXEC sp_lock')

SELECT TOP(2) * FROM  #splock

GO

/* Results

 

DB          spid  dbid  ObjId IndId Type  Resource    Mode  Status

msdb        51    4     0     0     DB                S     GRANT

Accounting  52    23    0     0     DB                S     GRANT

*/

----------

 

-- 14. SELECT INTO new table from dynamic stored procedure execution.

 

----------

-- Dynamic stored procedure to temporary table

----------

USE tempdb; 

GO 

-- SQL create dynamic stored procedure

CREATE PROCEDURE DynamicSprocToTempTable 

AS 

  BEGIN 

    DECLARE  @SQL NVARCHAR(MAX)

    SET @SQL = 'SELECT top (5) * from                 AdventureWorks.Purchasing.PurchaseOrderHeader 

                ORDER BY NEWID()' 

    -- Dynamic SQL

    EXEC Sp_executesql    @SQL 

  END 

GO 

 

-- Test stored procedure

EXEC tempdb.dbo.DynamicSprocToTempTable 

GO 

-- Select into temporary table from OPENQUERY

-- SQL select into temp table 

SELECT * INTO   #poh 

FROM   Openquery(SERVERALPHA,'exec tempdb.dbo.DynamicSprocToTempTable') 

GO 

 

SELECT PurchaseOrderID, VendorID, OrderDate 

FROM   #poh 

 

/* Results 

 

PurchaseOrderID  VendorID    OrderDate 

2662              50          2004-05-19 00:00:00.000 

2454              44          2004-05-01 00:00:00.000 

2547              96          2004-05-10 00:00:00.000 

901               54          2003-10-13 00:00:00.000 

2675              74          2004-05-22 00:00:00.000 

*/ 

GO 

 

-- Cleanup 

DROP PROCEDURE DynamicSprocToTempTable 

DROP TABLE #poh

----------

 

-- 15. SELECT INTO new table with UNIQUE ID column.





USE tempdb;

-- SQL select into with identity function

SELECT TOP (100) ID=identity(int,1,1), 

                        PurchaseOrderID=convert(int,PurchaseOrderID), OrderDate

INTO POH

FROM AdventureWorks.Purchasing.PurchaseOrderHeader ORDER BY NEWID()

GO

SELECT * from POH

GO

/* Partial results

 

ID    PurchaseOrderID   OrderDate

1     447               2003-09-06 00:00:00.000

2     1881              2004-03-07 00:00:00.000

3     2519              2004-05-08 00:00:00.000

4     1404              2004-01-13 00:00:00.000

*/

DROP TABLE tempdb.dbo.POH

GO

 

-- SQL select into with row_number function

SELECT TOP (100) ID=ROW_NUMBER() OVER(ORDER BY OrderDate DESC), 

                         PurchaseOrderID, OrderDate

INTO POH

FROM AdventureWorks.Purchasing.PurchaseOrderHeader

GO

SELECT * from POH

GO

/* Partial results

 

ID    PurchaseOrderID   OrderDate

1     4002              2004-10-23 00:00:00.000

2     3985              2004-09-03 00:00:00.000

3     3986              2004-09-03 00:00:00.000

4     3987              2004-09-03 00:00:00.000

5     3988              2004-09-03 00:00:00.000

*/

DROP TABLE tempdb.dbo.POH

GO

----------

 

-- 16. SELECT INTO table create is very fast.

 

-- SELECT INTO is minimally logged - inside transaction only

-- SELECT INTO not logged into the transaction log file

-- SELECT INTO table cannot be recovered with transaction log restore

-- SELECT INTO table can only be recovered after full database backup

USE AdventureWorks2008;

BEGIN TRANSACTION

SELECT * INTO ProdZ FROM Production.Product

SELECT COUNT(*) FROM ProdZ

-- Result: 504

ROLLBACK TRANSACTION

SELECT COUNT(*) FROM ProdZ

/* Msg 208, Level 16, State 1, Line 6

Invalid object name 'ProdZ'.

*/

----------

 

-- 17. SELECT INTO temporary table with GROUP BY aggregate query.





-- List bestseller products

-- SQL select into temporary table

USE Northwind; 

SELECT   ProductName, 

         TotalSold = Sum(Quantity) 

INTO #BestSellerProducts

FROM     [Order Details] od 

         INNER JOIN Products p 

           ON p.ProductID = od.ProductID 

GROUP BY ProductName 

HAVING   Sum(Quantity) > 1.75 * (SELECT Avg(TotalSold) 

                                 FROM   (SELECT   TotalSold = (Sum(Quantity)) 

                                         FROM     [Order Details] 

                                         GROUP BY ProductID) x) 

ORDER BY TotalSold DESC

GO

SELECT * FROM #BestSellerProducts

GO

/* Results

 

ProductName             TotalSold

Camembert Pierrot       1577

Raclette Courdavault    1496

Gorgonzola Telino       1397

Gnocchi di nonna Alice  1263

*/

 

-- Cleanup

DROP TABLE #BestSellerProducts

GO

----------

 

-- 18. Using SELECT INTO solution instead of deleting many (i.e. millions) rows.





-- SQL using SELECT INTO instead of huge delete - SQL delete table

-- SQL Server large delete - SQL delete millions of rows 

-- Note: this is a demo only with small tables 

USE tempdb; 

 

SELECT * 

INTO   SOH 

FROM   AdventureWorks.Sales.SalesOrderHeader 

GO 

-- (31464 row(s) affected) 

SELECT count(* ) 

FROM   SOH 

GO 

-- 31464 

 

/* We need to delete all records prior to 2004/01/01 like:

 

delete SOH where OrderDate < '2004-01-01' 

 

Since DELETE is a logged operation, it may take long especially with multiple indexes. 

Instead we build a brand new table with the records we need to keep 

and rebuild the indexes, defaults, etc, finally we switch the table with sp_rename. 

*/

-- Select into records we want to keep 

SELECT * 

INTO   SOHStage 

FROM   SOH 

WHERE  OrderDate >= '2004-01-01' 

GO 

-- (13950 row(s) affected) 

 

-- SQL rename tables  - switch new trimmed table for current table

BEGIN TRANSACTION 

EXEC sp_rename 

  SOH , 

  SOHArchive 

 

EXEC sp_rename 

  SOHStage , 

  SOH 

COMMIT TRANSACTION 

GO 

 

/* Messages 

Caution: Changing any part of an object name could break scripts and stored procedures. 

Caution: Changing any part of an object name could break scripts and stored procedures. 

*/ 

SELECT count(* ) 

FROM   SOH 

GO 

-- 13950 

 

-- Cleanup 

DROP TABLE tempdb.dbo.SOH 

DROP TABLE tempdb.dbo.SOHArchive

GO

------------

 

-- 19. Using SELECT INTO temporary table from view. 



-- Select into temporary table from view

-- Select from view into table 

-- SQL currency formatting - format money 

-- SQL coalesce

SELECT 

       [FullName]

      ,[SalesPersonID] AS StaffID

      ,[SalesTerritory]

      ,COALESCE('$'+convert(varchar,[2002],1),'') AS [2002]

      ,COALESCE('$'+convert(varchar,[2003],1),'') AS [2003]

      ,COALESCE('$'+convert(varchar,[2004],1),'') AS [2004]

  INTO #Sales

  FROM [AdventureWorks].[Sales].[vSalesPersonSalesByFiscalYears]

  ORDER BY FullName

GO

 

SELECT * FROM #Sales

ORDER BY FullName

GO

 

/* Partial results

 

FullName                StaffID     SalesTerritory    2002

David R Campbell        283         Northwest         $1,017,402.86

Garrett R Vargas        278         Canada            $930,259.47

Jae B Pak               285         United Kingdom    

Jillian  Carson         277         Central           $2,737,537.88

José Edvaldo Saraiva    282         Canada            $2,088,491.17

Linda C Mitchell        276         Southwest         $2,260,118.45

*/

 

-- Cleanup

DROP TABLE #Sales

GO

------------

 

-- 20. Using SELECT INTO for random sampling of a large table. 





-- SQL Random Select - See also tablesample

-- Random sampling in T-SQL - SQL Server random row selection

SELECT TOP (2) PERCENT * INTO SOHsample

FROM AdventureWorks2008.Sales.SalesOrderHeader

-- (630 row(s) affected)

------------

 

-- 21. SELECT INTO from STORED PROCEDURE EXECUTION. 





-- SQL select into table create from sproc

-- T-SQL dynamic SQL OPENQUERY - QUOTENAME 

/* 

DATA ACCESS to current SQL Server instance can be setup the following way 

exec sp_serveroption @server = 'PRODSVR\SQL2008' 

      ,@optname = 'DATA ACCESS' 

      ,@optvalue = 'TRUE' 

 

This way, OPENQUERY can be used against current instance

(Usually OPENQUERY is used to access linked servers.) 

*/ 

-- SQL 2008 new feature: instant assignment to @localvariable

DECLARE @DynamicQuery nvarchar(max) =

      'SELECT * 

      INTO BikeBOM 

      FROM OPENQUERY(' + QUOTENAME(CONVERT(sysname, @@SERVERNAME))+ ',

      ''EXECUTE [AdventureWorks2008].[dbo].[uspGetWhereUsedProductID] 400,

      ''''2003-11-21'''''')' 

PRINT @DynamicQuery 

/*

SELECT * 

INTO BikeBOM 

FROM OPENQUERY([PRODSVR\SQL2008],

'EXECUTE [AdventureWorks2008].[dbo].[uspGetWhereUsedProductID] 3,

''2003-12-01''')

*/

 

EXEC sp_executeSQL @DynamicQuery

 

 

SELECT TOP ( 5 ) * 

FROM BikeBOM 

ORDER BY NEWID() 

GO 

/* Partial results 

 

ProductAssemblyID ComponentID ComponentDesc

765               826         Road-650 Black, 58

769               826         Road-650 Black, 48

823               400         LL Mountain Rear Wheel

985               823         Mountain-500 Silver, 42

983               815         Mountain-400-W Silver, 46

*/ 

 

-- Cleanup

DROP TABLE BikeBOM

GO

------------

 

-- 22. SELECT INTO import data from Excel worksheet with distributed query . 

 

-- T-SQL import Excel worksheet into database table

SELECT *  

INTO ContactList

FROM OPENROWSET('Microsoft.Jet.OLEDB.4.0',

'Excel 8.0;Database=F:\data\excel\Contact.xls', 'SELECT * FROM [Contact$]')

-- (19972 row(s) affected)

------------

 









===================================



User Permissions 

===================



SELECT * FROM fn_my_permissions('<Username>', 'USER');

GO



select sys.schemas.name 'Schema', sys.objects.name Object, sys.database_principals.name username, sys.database_permissions.type permissions_type,

     sys.database_permissions.permission_name, 

     sys.database_permissions.state permission_state,

     sys.database_permissions.state_desc,

     state_desc + ' ' + permission_name + ' on ['+ sys.schemas.name + '].[' + sys.objects.name + '] to [' + sys.database_principals.name + ']' COLLATE LATIN1_General_CI_AS

 from sys.database_permissions

 join sys.objects on sys.database_permissions.major_id = 

     sys.objects.object_id

 join sys.schemas on sys.objects.schema_id = sys.schemas.schema_id

 join sys.database_principals on sys.database_permissions.grantee_principal_id = 

     sys.database_principals.principal_id

 order by 1, 2, 3, 5



------------------------------------------

==========================

-- Mainenence Plans Delete

==========================

use msdb

go

select * from sysjobs

where name like '%.Subplan_1%' -- to find the correct jobid

select * from sysjobschedules where job_id ='819607E8-9C99-4F53-B1EC-0E8C15388B5B' -- update job_id with your job id number

delete from [dbo].[sysjobschedules] where job_id ='565F6A0C-1A13-498B-9F6B-2F28AABD67F1' -- update job_id with your job id number

---------------------------------------------------------------------------------------------------------------------------------





=====================================================

Turn on Backup Compression for the Entire SQL Server: 

=====================================================



EXEC sys.sp_configure 'backup compression default', '1'

GO

RECONFIGURE WITH OVERRIDE

GO



=================================

-------Unused Indexes------------

=================================



IF OBJECT_ID('TEMPDB..#UnusedIndexes') IS NOT NULL

DROP TABLE #UnusedIndexes



CREATE TABLE #UnusedIndexes 

(

ID int identity(1,1)

,DatabaseName VARCHAR(123)

,SchemaName VARCHAR(123)

,TableName VARCHAR(123)

,IndexName VARCHAR(123)

,User_Updates INT

,User_SeeksScansLookups INT

,System_Updates INT

,System_SeeksScansLookups INT 

)



====================================



EXEC sp_MSForEachDB 'USE [?] ;

INSERT INTO #UnusedIndexes





SELECT DB_NAME() AS DatabaseName

, SCHEMA_NAME(o.Schema_ID) AS SchemaName

, OBJECT_NAME(ix_usage_stats.object_id) AS TableName

, ix.name AS IndexName

, ix_usage_stats.user_updates

, ix_usage_stats.user_seeks + ix_usage_stats.user_scans + ix_usage_stats.user_lookups

AS [User SeeksScansLookups]

, ix_usage_stats.system_updates                         

, ix_usage_stats.system_seeks + ix_usage_stats.system_scans + ix_usage_stats.system_lookups

AS [System SeeksScansLookups]

FROM sys.dm_db_index_usage_stats ix_usage_stats

INNER JOIN sys.indexes ix ON ix_usage_stats.object_id = ix.object_id

AND ix_usage_stats.index_id = ix.index_id

INNER JOIN sys.objects o ON ix.object_id = o.object_id

WHERE ix_usage_stats.database_id = DB_ID()

AND ix.name IS NOT NULL -- exclude heaps

AND ix.type <> 1 -- exclude the clustered indexes

AND o.is_ms_shipped = 0 -- exclude system objects

AND o.type NOT IN(''F'', ''UQ'') -- exclude the foreign keys and unique contraints

AND ix_usage_stats.user_seeks = 0

AND ix_usage_stats.user_scans = 0

AND ix_usage_stats.user_lookups = 0

'

------------------------------------------



SELECT top 25 uix.DatabaseName

,uix.SchemaName 

,uix.IndexName

,uix.TableName

,uix.User_Updates

,uix.User_SeeksScansLookups

,uix.System_Updates

,uix.System_SeeksScansLookups

,'DROP INDEX [' +uix.IndexName+ '] ON [' +uix.DatabaseName+ '].[' +uix.SchemaName+ '].[' +uix.TableName+ ']' as [DROP INDEX Statement]

FROM #UnusedIndexes uix

ORDER BY uix.User_Updates desc



=========================================

Mode - Database (Single, Read Only, Full)

===============

USE master;

GO

ALTER DATABASE AdventureWorks2012

SET SINGLE_USER

WITH ROLLBACK IMMEDIATE;

GO

ALTER DATABASE AdventureWorks2012

SET READ_ONLY;

GO

ALTER DATABASE AdventureWorks2012

SET MULTI_USER;

GO



---Blocking----

-----------------------------------------

CREATE  PROCEDURE [dbo].[BlockersList] AS




SELECT CONVERT(CHAR(5), blocked.spid) + ' BY  ' + CONVERT(CHAR(5), blocked.blocked) 	



AS 'BLOCKED SPID(S)',
       SUBSTRING(RTRIM(blocker.nt_domain) + '\' + blocker.hostname, 1, 25) 

			AS HOSTNAME, -- Changed 'blocked.' to 'blocker.'


       

SUBSTRING(blocked.loginame, 1, 25) +'(' + CONVERT(CHAR(5), 

blocked.spid) + ')' 	AS [BLOCKED NAME], 
       RTRIM(SUBSTRING(blocker.program_name, 1, 30)) 

			AS 'PROGRAM NAME',                               

-- Changed 'blocked.' to 'blocker.'
       RTRIM(SUBSTRING(blocker.program_name, 1, 30)) 

			AS 'BLOCKING PROGRAM NAME', 
	   case when blocker.blocked = 0 then
		   '**' + RTRIM(SUBSTRING(blocker.loginame, 1, 25)) +'(' + CONVERT(CHAR(5), blocked.blocked) + ')**'
	   

			else
           RTRIM(SUBSTRING(blocker.loginame, 1, 25)) +'(' + CONVERT(CHAR(5), blocked.blocked) + ')' 
	   

			end AS [BLOCKER NAME], blocker.hostprocess as [BLOCKER HOST PROCESS]

FROM   master..sysprocesses blocked (nolock) INNER JOIN
       master..sysprocesses blocker (nolock) ON blocker.spid = blocked.blocked  
WHERE  (blocked.blocked > 0) 


			AND    (DB_NAME(blocked.dbid) = 'rniblive') 
AND    (blocked.spid <> blocker.blocked)
order by blocked.blocked desc






/*
SELECT     CONVERT(CHAR(3), BlockedSPID.spid) + ' BY  ' + CONVERT(CHAR(3), BlockedSPID.blocked) 

			AS 'BLOCKED SPID(S)', 
                      SUBSTRING(RTRIM(BlockedSPID.nt_domain) + '\' + BlockedSPID.hostname, 1, 25) AS HOSTNAME, SUBSTRING(BlockedSPID.loginame, 1, 25) 
                      

			AS [BLOCKED NAME], RTRIM(SUBSTRING(BlockedSPID.program_name, 1, 30)) AS 'PROGRAM NAME', SUBSTRING(Blocker.loginame, 1, 25) 
                     

			AS [BLOCKER NAME]
FROM         	master..sysprocesses BlockedSPID INNER JOIN
                      

							master..sysprocesses Blocker ON BlockedSPID.blocked = Blocker.spid




WHERE     (BlockedSPID.blocked > 0) AND (DB_NAME(BlockedSPID.dbid) = 'rniblive') AND (BlockedSPID.spid <> BlockedSPID.blocked)











-----Access to Schema & objects----

-----------------------------------

GRANT SELECT ON OBJECT::[Scheme].[proc_SelectUserB] TO [SchemaBUsesSchemaAProc] 

go

===================================







====================

Business Dates

----------------

--First Day of Last Year

SELECT DATEADD(YEAR, DATEDIFF(YEAR, '19000101', GETDATE()) - 1 , '19000101')

AS [FIRST DAY OF LAST YEAR];

GO



--First Day of This Year

SELECT DATEADD(YEAR, DATEDIFF(YEAR, '19000101', GETDATE()), '19000101')

AS [FIRST DAY OF This YEAR];

GO



--First Day of Next Year

SELECT DATEADD(YEAR, DATEDIFF(YEAR, '19000101', GETDATE()) + 1 , '19000101')

AS [FIRST DAY OF NEXT YEAR];

GO



--Last Day of Last Year

SELECT DATEADD(d, -1, DATEADD(YEAR, DATEDIFF(YEAR, '19000101', GETDATE()), '19000101'))

  AS [LAST DAY OF This YEAR];

GO



--Last Day of This Year

SELECT DATEADD(d, -1, DATEADD(YEAR, DATEDIFF(YEAR, '19000101', GETDATE()) + 1 , '19000101'))

  AS [LAST DAY OF This YEAR];

GO



--Last Day of Next Year

SELECT DATEADD(d, -1, DATEADD(YEAR, DATEDIFF(YEAR, '19000101', GETDATE()) + 2 , '19000101'))

  AS [LAST DAY OF NEXT YEAR];

GO



===============================================================================================

-- To Get First Day of Previous Month

SELECT DATEADD(MONTH, DATEDIFF(MONTH, '19000101', GETDATE()) - 1, '19000101')

  AS [FIRST DAY Previous MONTH];

GO 

-- To Get First Day of Current Month

SELECT DATEADD(MONTH, DATEDIFF(MONTH, '19000101', GETDATE()), '19000101')

  AS [FIRST DAY CURRENT MONTH];

GO



-- To Get First Day of Next Month

SELECT DATEADD(MONTH, DATEDIFF(MONTH, '19000101', GETDATE()) + 1, '19000101')

  AS [FIRST DAY NEXT MONTH];

GO



-- To Get Last Day of Previous Month

SELECT DATEADD(D, -1, DATEADD(MONTH, DATEDIFF(MONTH, '19000101', GETDATE()), '19000101'))

AS [LAST DAY Previous MONTH];

GO 



-- To Get Last Day of This Month

SELECT DATEADD(D, -1, DATEADD(MONTH, DATEDIFF(MONTH, '19000101', GETDATE()) + 1, '19000101'))

AS [LAST DAY This MONTH];

GO



-- To Get Last Day of Next Month

SELECT DATEADD(D, -1, DATEADD(MONTH, DATEDIFF(MONTH, '19000101', GETDATE()) + 2, '19000101'))

AS [LAST DAY NEXT MONTH];

GO

===================================================

-- To Get Midnight Yesterday

SELECT DATEADD(d, -1, DATEDIFF(d, 0, GETDATE()))

  AS [Midnight Yesterday];



-- To Get Midnight Today

SELECT DATEADD(d, -0, DATEDIFF(d, 0, GETDATE()))

  AS [Midnight Today];



-- To Get Midnight Tomorrow

SELECT DATEADD(d, 1, DATEDIFF(d, 0, GETDATE()))

  AS [Midnight Tomorrow];



================================================

--To Get 11:59:59 Yesterday

SELECT DATEADD(ss, (60*60*24)-1, DATEADD(d, -1, DATEDIFF(d, 0, GETDATE())))

  AS [11:59:59 Yesterday];





--To Get Noon Yesterday

SELECT DATEADD(hh, 12, DATEADD(d, -1, DATEDIFF(d, 0, GETDATE())))

  AS [Noon Yesterday];





--To Get 11:59:59:997 Yesterday

SELECT DATEADD(ms, (1000*60*60*24)-2, DATEADD(d, -1, DATEDIFF(d, 0, GETDATE())))

  AS [11:59:59.997 Yesterday];



==================

Quick - Index Defrag Script----

==========================

-- Specify your Database Name

USE LMS;

GO

-- Declare variables 

SET NOCOUNT ON;

DECLARE 

@tablename VARCHAR(128);

DECLARE @execstr VARCHAR(255);

DECLARE @objectid INT;

DECLARE @indexid INT;

DECLARE @frag decimal;

DECLARE @maxfrag decimal;



-- Decide on the maximum fragmentation to allow for.

SELECT @maxfrag = 30.0;



-- Declare a cursor.

DECLARE tables CURSOR FOR

SELECT CAST(TABLE_SCHEMA AS VARCHAR(100))

+'.'+CAST

(TABLE_NAME AS VARCHAR(100))

AS Table_Name

FROM INFORMATION_SCHEMA.TABLES

WHERE TABLE_TYPE = 'BASE TABLE';



-- Create the table.

CREATE TABLE #fraglist (

ObjectName CHAR(255),

ObjectId INT,

IndexName CHAR(255),

IndexId INT,Lvl INT,

CountPages INT,

CountRows INT,

MinRecSize INT,

MaxRecSize INT,

AvgRecSize INT,

ForRecCount INT,

Extents INT,

ExtentSwitches INT,

AvgFreeBytes INT,

AvgPageDensity INT,

ScanDensity decimal,

BestCount INT,

ActualCount INT,

LogicalFrag decimal,

ExtentFrag decimal);



-- Open the cursor.

OPEN tables;



-- Loop through all the tables in the database.

FETCH NEXT

FROM tables

INTO @tablename;

WHILE @@FETCH_STATUS = 0BEGIN;



-- Do the showcontig of all indexes of the table

INSERT INTO #fraglist

EXEC ('DBCC SHOWCONTIG (''' + @tablename + ''')

WITH FAST, TABLERESULTS, ALL_INDEXES, NO_INFOMSGS');

FETCH NEXT

FROM tables

INTO @tablename;

END;



-- Close and deallocate the cursor.

CLOSE tables;

DEALLOCATE tables;



-- Declare the cursor for the list of indexes to be defragged.

DECLARE indexes CURSOR FOR

SELECT ObjectName, ObjectId, IndexId, LogicalFrag

FROM #fraglist

WHERE LogicalFrag >= @maxfrag AND INDEXPROPERTY (ObjectId, IndexName, 'IndexDepth') > 0;



-- Open the cursor.

OPEN indexes;



-- Loop through the indexes.

FETCH NEXT

FROM indexes

INTO @tablename, @objectid, @indexid, @frag;

WHILE @@FETCH_STATUS = 0BEGIN;

PRINT 'Executing DBCC INDEXDEFRAG (0, ' + RTRIM(@tablename) + ',

' + RTRIM(@indexid) + ') - fragmentation currently '+ RTRIM(CONVERT(

VARCHAR(15),@frag)) + '%';

SELECT @execstr = 'DBCC INDEXDEFRAG (0, ' + RTRIM(@objectid) + ',

' + RTRIM(@indexid) + ')';

EXEC (@execstr);

FETCH NEXT

FROM indexes

INTO @tablename, @objectid, @indexid, @frag;

END;



-- Close and deallocate the cursor.

CLOSE indexes;

DEALLOCATE indexes;



-- Delete the temporary table.

DROP TABLE #fraglist;

GO

======================

Memory per DB Using

----------------------------

SELECT	DB_NAME(database_id),
		COUNT (*) * 8 / 1024 AS MBUsed
FROM	sys.dm_os_buffer_descriptors
GROUP BY	database_id
ORDER BY	COUNT (*) * 8 / 1024 DESC
===============================================

Database Memory Consumption. -- Updated Query 

SELECT DB_NAME(database_id) AS [Database Name],
COUNT(*) * 8/1024.0 AS [Cached Size (MB)]
FROM sys.dm_os_buffer_descriptors
WHERE database_id > 4 -- system databases
AND database_id <> 32767 -- ResourceDB
GROUP BY DB_NAME(database_id)    
ORDER BY [Cached Size (MB)] DESC OPTION (RECOMPILE);

------------------------

Indexes - troubleshooting

---------------------------------



=====================

set nocount on;

set transaction isolation level read uncommitted;

select

   count(*)as cached_pages_count,

   (COUNT(*) * 8.0) / 1024 AS Total_MB_Occupied, -- convert pages into MB -  the page size is 8 KB for sql server

   obj.name as objectname,

   ind.name as indexname,

   obj.index_id as indexid

from sys.dm_os_buffer_descriptors as bd

inner join

(

    select       object_id as objectid,

                       object_name(object_id) as name,

                       index_id,allocation_unit_id

    from sys.allocation_units as au

        inner join sys.partitions as p

            on au.container_id = p.hobt_id

                and (au.type = 1 or au.type = 3)

    union all

    select       object_id as objectid,

                       object_name(object_id) as name,

                       index_id,allocation_unit_id

    from sys.allocation_units as au

        inner join sys.partitions as p

            on au.container_id = p.partition_id

                and au.type = 2

) as obj

    on bd.allocation_unit_id = obj.allocation_unit_id

left outer join sys.indexes ind 

on  obj.objectid = ind.object_id

and  obj.index_id = ind.index_id

where bd.database_id = db_id()

and bd.page_type in ('data_page', 'index_page')

group by obj.name, ind.name, obj.index_id

order by cached_pages_count desc

-------------------------------------------------------

Indexes -Identify HEAPS - Create Clustered indexes on them

-------------------------------------------------------------------------

declare @create_indexes nvarchar(max);

set @create_indexes = N'';



select

    @create_indexes = @create_indexes + 

        'create clustered index ' + quotename('IX_' + object_name(i.object_id)) + 

        char(13) + char(10) +

        'on ' + quotename(object_name(i.object_id)) + '(' + quotename(c.name) + ');' +

        char(13) + char(10) + 

        'go' + 

        char(13) + char(10)

from sys.indexes i

inner join sys.columns c

on i.object_id = c.object_id

where i.type = 0

and c.is_identity = 1;



print @create_indexes;

------------------------------

Fragmentation:

================



SELECT

    db_name(ps.database_id)AS'Database Name',

    object_name(ps.OBJECT_ID)AS'Database Object',

    ps.index_id,

    b.name,

    ps.avg_fragmentation_in_percent

FROM sys.dm_db_index_physical_stats(DB_ID(),NULL,NULL,NULL,NULL)AS ps

INNER JOIN sys.indexes AS b ON ps.OBJECT_ID=b.OBJECT_ID

AND ps.index_id=b.index_id

WHERE ps.database_id=DB_ID()

ORDER BY

    ps.avg_fragmentation_in_percent DESC

GO

-----------------------------------------------

==================

Number of connections - per DB

----------------------------

SELECT

 DB_NAME (dbid) as DBName, 

COUNT (dbid) as NumberOfConnections, loginame as LoginName

FROM

    sys.sysprocesses

WHERE dbid > 0

GROUP BY 

    dbid, loginame

-------------------------------

And this gives the totals:

SELECT 

    COUNT(dbid) as TotalConnections

FROM

    sys.sysprocesses

WHERE 

    dbid > 0







=================

Check to see which Database is Mirrored:

-------------------------------------------------

SELECT



A.name,

CASE

   WHEN B.mirroring_state is NULL THEN 'Mirroring is not configured'

   ELSE 'Mirroring is configured'

END as MirroringState

FROM

sys.databases A

INNER JOIN sys.database_mirroring B

ON A.database_id=B.database_id WHERE a.database_id > 4 ORDER BY A.NAM



=============

Size of the DB Backupset Per Server

--------------------------------------------

use msdb

go

/* Please change device_type and backupset type combination as you need.

backupmediafamily device_type

2 = File

5 = Tape



backupset type

L = Log

I = Differential

D = Full

*/



SELECT

      (SUM(backup_size) + SUM(1536)) / 1024 / 1024 As MBs,

      (SUM(backup_size) + SUM(1536)) /1024 / 1024 / 1024 As GBs

FROM

      backupset

INNER JOIN

(

      SELECT

            database_name,

            MAX(backup_start_date) as LastFullBackupDate

      FROM

            backupset

      WHERE

            media_set_id IN (SELECT media_set_id FROM backupmediafamily WHERE device_type = 2) AND

            type = 'D'

      GROUP BY

            database_name

) AS GetLastDate

ON

      backupset.database_name = GetLastDate.database_name AND

      backupset.backup_start_date = GetLastDate.LastFullBackupDate

======================================



Truncate DB Logfile SQL server 2008 R2 (Shrink)

-----------------------------------------------

USE [DBSAdmin]

GO

ALTER DATABASE [DBSAdmin] SET RECOVERY SIMPLE WITH NO_WAIT

DBCC SHRINKFILE(DBSAdmin_log, 1)

ALTER DATABASE [DBSAdmin] SET RECOVERY FULL WITH NO_WAIT

GO



----------------------------------------------------------

TRUNCATE DB LOGFILE SQL SERVER 2005

----------------------------------- 

BACKUP LOG  [HRnet] WITH TRUNCATE_ONLY;

DBCC SHRINKFILE (HRNET_LOG, 10) WITH NO_INFOMSGS



-----------------------------------

Current User Activity:

=================



GO

select sys.dm_exec_sessions.session_id,

sys.dm_exec_sessions.host_name,

sys.dm_exec_sessions.program_name,

sys.dm_exec_sessions.client_interface_name,

sys.dm_exec_sessions.login_name,

sys.dm_exec_sessions.nt_domain,

sys.dm_exec_sessions.nt_user_name,

sys.dm_exec_connections.client_net_address,

sys.dm_exec_connections.local_net_address,

sys.dm_exec_connections.connection_id,

sys.dm_exec_connections.parent_connection_id,

sys.dm_exec_connections.most_recent_sql_handle,

(select text from master.sys.dm_exec_sql_text(sys.dm_exec_connections.most_recent_sql_handle )) as sqlscript,

(select db_name(dbid) from master.sys.dm_exec_sql_text(sys.dm_exec_connections.most_recent_sql_handle )) as databasename,

(select object_id(objectid) from master.sys.dm_exec_sql_text(sys.dm_exec_connections.most_recent_sql_handle )) as objectname

from sys.dm_exec_sessions inner join sys.dm_exec_connections

on sys.dm_exec_connections.session_id=sys.dm_exec_sessions.session_id

where login_name='VENTURAUK\rk1901'

---------------------------------------------------------

===================

BlackBox - Default Trace 

-----------------------------

SELECT traceid, value FROM [fn_trace_getinfo](NULL)  -- This shows which is the current .trc file to use.

WHERE [property] = 2;

==========================

SELECT	*			  

FROM [fn_trace_gettable]('D:\Data\MSSQL\MSSQL10_50.VHS28MBSQL04\MSSQL\Log\log_15.trc', DEFAULT) 

where TextData is not null 

ORDER BY StartTime;   -- Selects and reads data from the current selected .trc file.

====================================================================

move tempdb

-----------------

USE MASTER


GO


SELECT name, physical_name AS Location
FROM sys.master_files
WHERE database_id = DB_ID(N'tempdb');


GO

USE master;


GO


ALTER DATABASE tempdb
MODIFY FILE
(NAME = tempdev, FILENAME = 'T:\TEMPDB\DATA\tempdb.mdf'); -- new path name goes here


GO


ALTER DATABASE tempdb
MODIFY FILE
(NAME = templog, FILENAME = 'T:\TEMPDB\LOGS\tempdb.ldf'); -- new path name goes here


GO  -- Restart the SQL server and the new path will be configured 


========================

Security - Grant a User access to Create Stored Procedures

----------------------------------------------------

GRANT ALTER ON SCHEMA::dbo TO 

GRANT CREATE PROCEDURE TO [VENTURAUK\rk1901]

------------------------------------------

--Encryption--

-----------------------

use MIGDATABASE

CREATE MASTER KEY ENCRYPTION BY 

   PASSWORD = 'P@$$ible##'



   use MIGDATABASE

CREATE CERTIFICATE IVR_cert

   WITH SUBJECT = 'IVR Encryption'



use MIGDATABASE

CREATE SYMMETRIC KEY IVR

    WITH ALGORITHM = AES_256

    ENCRYPTION BY CERTIFICATE IVR_cert



	use MIGDATABASE

BACKUP CERTIFICATE IVR_cert TO FILE = 'c:\DBAShare\Cert.txt'

    WITH PRIVATE KEY ( FILE = 'c:\DBAShare\Key.txt' , 

    ENCRYPTION BY PASSWORD = 'P@$$ible##')



	ALTER DATABASE MIGDATABASE SET ENCRYPTION ON

-------------------------------------------------



Processor & Cores

------------------

SELECT ( cpu_count / hyperthread_ratio )AS NumberOfPhysicalCPUs

, CASE

WHEN hyperthread_ratio = cpu_count THEN cpu_count

ELSE ( ( cpu_count - hyperthread_ratio ) / ( cpu_count / hyperthread_ratio ) )

END AS NumberOfCoresInEachCPU

, CASE

WHEN hyperthread_ratio = cpu_count THEN cpu_count

ELSE ( cpu_count / hyperthread_ratio ) * ( ( cpu_count - hyperthread_ratio ) / ( cpu_count / hyperthread_ratio ) )

END AS TotalNumberOfCores

, cpu_count AS NumberOfLogicalCPUs

, CONVERT(MONEY, Round(physical_memory_in_bytes / 1073741824.0, 0)) AS TotalRAMInGB

FROM

sys.dm_os_sys_info

------------------------------------------



====================

Find when the next SQL job Runs. 

=====================

USE msdb

 ;WITH CTE AS (SELECT schedule_id, job_id, RIGHT('0'+CAST(next_run_time AS VARCHAR(6)),6) AS next_run_time, next_run_date

 FROM sysjobschedules)

 SELECT A.name Job_Name,

 'Will be running today at '+

 SUBSTRING(CONVERT(VARCHAR(10), CASE WHEN SUBSTRING (CONVERT(VARCHAR(10),next_run_time) , 1 ,2) > 12

 THEN SUBSTRING (CONVERT(VARCHAR(10),next_run_time),1,2) -12

 ELSE SUBSTRING (CONVERT(VARCHAR(10),next_run_time),1,2) END),1,2)

 +':'+SUBSTRING (CONVERT(VARCHAR(10), next_run_time),3,2)

 +':'+SUBSTRING (CONVERT(VARCHAR(10), next_run_time ),5,2) 'Scheduled At'

 FROM sysjobs A ,CTE B

 WHERE A.job_id = B.job_id

 AND SUBSTRING(CONVERT(VARCHAR(10),next_run_date) , 5,2) +'/'+

 SUBSTRING(CONVERT(VARCHAR(10),next_run_date) , 7,2) +'/'+

 SUBSTRING(CONVERT(VARCHAR(10),next_run_date),1,4) = CONVERT(VARCHAR(10),GETDATE(),101)

 AND (SUBSTRING( CONVERT(VARCHAR(10),

 CASE WHEN SUBSTRING (CONVERT(VARCHAR(10),next_run_time) , 1 ,2) > 12

 THEN SUBSTRING (CONVERT(VARCHAR(10),next_run_time) , 1 ,2) -12

 ELSE SUBSTRING (CONVERT(VARCHAR(10),next_run_time) , 1 ,2) END),1,2)

 +':'+SUBSTRING (CONVERT(VARCHAR(10), next_run_time ),3,2)

 +':'+SUBSTRING (CONVERT(VARCHAR(10), next_run_time ),5,2)) >

 SUBSTRING (CONVERT( VARCHAR(30) , GETDATE(),9),13,7)

 













==========================

Truncate All tables in a database

--------------------------



use DBSAdmin

GO

-- disable all constraints

EXEC sp_msforeachtable "ALTER TABLE ? NOCHECK CONSTRAINT all"



-- delete data in all tables

EXEC sp_MSForEachTable "DELETE FROM ?"



-- enable all constraints

exec sp_msforeachtable "ALTER TABLE ? WITH CHECK CHECK CONSTRAINT all"



=============================

Schema Login wont drop

=============================



Change Schema ownership - to drop logins after restore



USE MS

GO

ALTER AUTHORIZATION ON SCHEMA::[db_datawriter] TO [db_datawriter]

GO

===================



===========================

SQL Compatibility Mode

==========================



DECLARE @sql VARCHAR(max),

@Text VARCHAR(max),

@ProcName VARCHAR(200),

@ProcName1 VARCHAR(200)



DECLARE @T TABLE (ProcName VARCHAR(200), sql VARCHAR(max), ErrorMessage VARCHAR(4000))



DECLARE c Cursor FOR

SELECT O.Name, C.Text

FROM sysobjects O

JOIN syscomments C ON o.ID=C.ID

WHERE O.XType IN ('P','TF','FN')

and C.text IS NOT NULL

ORDER BY O.Name, C.colid



Open C

FETCH NEXT FROM c INTO @ProcName, @Text 

SET @sql=@Text

SET @ProcName1=@ProcName



WHILE @@FETCH_STATUS = 0 BEGIN



FETCH NEXT FROM c INTO @ProcName, @Text 

IF @@FETCH_STATUS = 0 AND @ProcName1=@ProcName BEGIN

SET @sql=@sql+@Text 

END ELSE BEGIN

SET @sql = REPLACE(@sql, @ProcName1, 'Temp_TestProc_DeleteMe') -- change proc name

IF EXISTS (SELECT * FROM sysobjects WHERE Name='Temp_TestProc_DeleteMe' AND XType='P') EXEC('DROP PROC Temp_TestProc_DeleteMe')

IF EXISTS (SELECT * FROM sysobjects WHERE Name='Temp_TestProc_DeleteMe' AND XType IN ('TF','FN')) EXEC('DROP FUNCTION Temp_TestProc_DeleteMe')



BEGIN TRY

EXEC(@sql) -- try to create the proc

END TRY



BEGIN CATCH

INSERT @T values (@ProcName1, @sql, ERROR_MESSAGE()) -- record procs that couldn't be created

END CATCH



print @ProcName1

SET @sql=@Text

SET @ProcName1=@ProcName



END

END



CLOSE c

DEALLOCATE c



IF EXISTS (SELECT * FROM sysobjects WHERE Name='Temp_TestProc_DeleteMe' AND XType='P') EXEC('DROP PROC Temp_TestProc_DeleteMe')

IF EXISTS (SELECT * FROM sysobjects WHERE Name='Temp_TestProc_DeleteMe' AND XType IN ('TF','FN')) EXEC('DROP FUNCTION Temp_TestProc_DeleteMe')

SELECT * FROM @T

----------------------------------------------------------------------------------



List DB's Recovery Model 

---------------------------

Foreachdb....

==========================

EXECUTE master.sys.sp_MSforeachdb 'USE [?]; EXEC sp_helpfile' 

==========================

Service Packs & Product Details 

=============================

SELECT @@VERSION ,SERVERPROPERTY('ProductLevel') ServicePack

EXEC master..xp_msver

EXEC sp_server_info

------------------------------------------------------------



select * from sysdatabases 

 where DATABASEPROPERTYEX(name, 'Recovery') IN ('FULL') -- can also do a NOT IN (BULK LOGGED) also

============================

---Sysadmin Permissions

============================

USE MASTER

GO

SELECT * FROM sys.fn_builtin_permissions('SERVER') ORDER BY permission_name;

============================

POWERSHELL - SQL server Jobs

-----------

--Find all Owners of Jobs on SQL Server

===========================

USE msdb;



SELECT

A.Name AS JobName,

B.name AS JobOwner

FROM dbo.sysjobs A

inner join master.sys.syslogins B on

A.owner_sid = B.sid;

============================

Powershell Syntax

============================

[System.Reflection.Assembly]::LoadWithPartialName(‘Microsoft.SqlServer.Smo’) | out-null



$InstanceName = "." 

$NewOwnerLoginName = "sa"



$smosvr = New-Object (‘Microsoft.SqlServer.Management.Smo.Server’) $InstanceName 

$agent = $smosvr.JobServer;



$agent.Jobs | % { 

    $_.set_OwnerLoginName($NewOwnerLoginName); 

    $_.Alter(); 

    }



------------------------------------------



===========================================

Orphaned Logins Schema Changes Schema Owner

===========================================



/* Orphaned User Management when Bound To a Schema  */



Use <databasename> 

go 

select DBPrincipal_2.name as role, DBPrincipal_1.name as owner 

from sys.database_principals as DBPrincipal_1 inner join sys.database_principals as DBPrincipal_2 

on DBPrincipal_1.principal_id = DBPrincipal_2.owning_principal_id 

where DBPrincipal_1.name = '<username>'



==============================

select * from information_schema.schemata

where schema_owner = '<username>'

==============================

USE [MSCommsDB]

GO

ALTER AUTHORIZATION ON ROLE::[db_owner] TO [dbo]

GO

==============================

--------------------------------------------------------------------------------



USE [DatabaseName]

GO

 ALTER AUTHORIZATION ON SCHEMA::[<Username>] TO [dbo]







DBA Survival Scripts & Tips

=========================================

---sys.servers who created server objects ---------



select name, modify_date from sys.servers



=========================================

--Alter the Database Schema back to dbowner

USE [HDNL_IVR_PROD]

GO

ALTER AUTHORIZATION ON SCHEMA::[db_owner] TO [db_owner]

GO



=============================================

Recovery Model

===============



USE [master]

GO

ALTER DATABASE [DBSAdmin] SET RECOVERY FULL WITH NO_WAIT

GO



----------------------------------

USER Create

==================================

-- Create user for SQL Authentication

CREATE LOGIN giftcarduser WITH PASSWORD = '(g1fTc4rd',

DEFAULT_DATABASE = [MnSGiftCardPROD]

GO

-- Now add user to database

USE MnSGiftCardPROD;

CREATE USER giftcarduser FOR LOGIN giftcarduser;

GO

====================================





EXEC

sp_configure ’show advanced options’, 1

GO



CONFIGURE WITH OVERRIDE;

GO



EXEC

sp_configure ‘Ole Automation Procedures’, 1

GO



RECONFIGURE WITH OVERRIDE;

GO



---------------------------------

=============================

COLLATION change

=============================



select 'alter table [' + s.name + '].[' + t.name + '] alter column [' + c.name + '] ' + 

                ty.name + case when ty.name not in ('text', 'sysname') then '(' + case when c.max_length > 0 then 

                case when ty.name not in ('nchar', 'nvarchar') then convert(varchar, c.max_length) else convert(varchar, c.max_length/2) end else 'max' end +



                ')' else '' end + ' collate Latin1_General_CI_AS ' + 

                case when c.is_nullable = 0 then 'NOT ' else '' end + 'NULL' 

from (sys.columns c inner join sys.types ty on c.system_type_id = ty.system_type_id) inner join 

                (sys.objects t inner join sys.schemas s on t.schema_id = s.schema_id) on c.object_id = t.object_id 

where t.type='U' and c.collation_name is not null and ty.name <> 'sysname' 

order by s.name, t.name, c.column_id 



=================================



Configure XP_CmdShell

-----------------------------

EXEC sp_configure 'show advanced options', 1

GO

RECONFIGURE

GO

EXEC sp_configure 'xp_cmdshell', 1

GO

RECONFIGURE

GO 

------------------------------------------------------

---CHANGE db OWNER OF ALL DB'S OTHER THAN SYSTEM------

======================================================

USE master

GO



declare @dbname sysname

declare c_loop cursor for

select name from sysdatabases

where sid <> 0x01

order by name



open c_loop

fetch next from c_loop into @dbname

while @@fetch_status <> -1 begin -- determines loop is continuing

if @@fetch_status <> -2 begin -- determines record is still available (not dirty)

print 'use ' + @dbname

print 'g' + 'o'

print 'exec sp_changedbowner ''VENTURAUK\SVCSPFAdmin'''

print 'g' + 'o'

print ''

end

fetch next from c_loop into @dbname

end

close c_loop

deallocate c_loop



=============================================

---Basic Restore a Database Script---

-------------------------------------

RESTORE DATABASE [LMS] FROM  

DISK = N'F:\BACKUP\UserDatabases\LMS\LMS_backup_2013_05_29_094915_8081574.bak' 

WITH  FILE = 1,  NOUNLOAD,  STATS = 10

GO

------------------------------------------------

================================================

--Maintenance Plans 2005 - Delete Maint SQL 2005

-------------------------------------------------

USE msdb

go

BEGIN TRY

	DECLARE @errno INT, @errmsg varchar(100)

	DECLARE @mpname varchar(200)



	--Set the NAME of the Rogue Maintenance plan here!

	SET @mpname = 'NAME OF MAINTENANCE PLAN HERE'



	BEGIN TRAN



	-- Delete the JobStep Logs for this plan's jobs

	-- SELECT jl.*	

	DELETE dbo.sysjobstepslogs	

	FROM 

		dbo.sysdtspackages90 as pk

		JOIN dbo.sysmaintplan_subplans as sb on (pk.id = sb.plan_id)

		JOIN dbo.sysjobsteps as js ON (sb.job_id = js.job_id)

		JOIN dbo.sysjobstepslogs as jl on (js.job_id = jl.step_uid)

	 WHERE pk.name = @mpname



	-- Delete the JobHistory for this plan's jobs

	--SELECT jh.*	

	DELETE dbo.sysjobhistory	

	FROM 

		dbo.sysdtspackages90 as pk

		JOIN dbo.sysmaintplan_subplans as sb on (pk.id = sb.plan_id)

		JOIN dbo.sysjobhistory as jh ON (sb.job_id = jh.job_id)

	WHERE pk.name = @mpname



	-- Delete the Job Schedules for this plan

	--SELECT js.*

	DELETE dbo.sysjobschedules	

	FROM 

		dbo.sysdtspackages90 as pk

		JOIN dbo.sysmaintplan_subplans as sb on (pk.id = sb.plan_id)

		JOIN dbo.sysjobschedules AS js on(sb.schedule_id = js.schedule_id)

	 WHERE pk.name = @mpname



	-- Delete the JobSteps for this plan's jobs

	--SELECT js.*

	DELETE dbo.sysjobsteps	

	FROM 

		dbo.sysdtspackages90 as pk

		JOIN dbo.sysmaintplan_subplans as sb on (pk.id = sb.plan_id)

		JOIN dbo.sysjobsteps as js ON (sb.job_id = js.job_id)

	WHERE pk.name = @mpname



	-- Delete the Jobs for this plan

	--SELECT sj.*

	DELETE dbo.sysjobsteps	

	FROM 

		dbo.sysdtspackages90 as pk

		JOIN dbo.sysmaintplan_subplans as sb on (pk.id = sb.plan_id)

		JOIN dbo.sysjobs as sj ON (sb.job_id = sj.job_id)

	WHERE pk.name = @mpname

	

	-- Delete the Plan LOGS for this plan

	--SELECT pl.*

	DELETE dbo.sysmaintplan_log	

	FROM 

		dbo.sysmaintplan_log as pl

		join dbo.sysdtspackages90 as pk ON (pk.id = pl.plan_id)

	WHERE pk.name = @mpname



	-- Delete the SUB-Plans for this Plan

	--SELECT sp.*

	DELETE dbo.sysmaintplan_subplans	 

	FROM 

		dbo.sysmaintplan_subplans as sp

		join dbo.sysdtspackages90 as pk ON (pk.id = sp.plan_id)

	WHERE pk.name = @mpname



	-- Delete the PLAN

	-- SELECT * 

	DELETE dbo.sysdtspackages90	

	FROM dbo.sysdtspackages90

	WHERE name = @mpname



	-- All done!

	COMMIT WORK

END TRY

BEGIN CATCH

	SELECT @errno = ERROR_NUMBER() ,@errmsg = ERROR_MESSAGE()

	IF (@@TRANCOUNT > 0)

	BEGIN

		ROLLBACK TRAN

	END

	RAISERROR(@errmsg,16,127)

END CATCH

GO



=====================================================



ROBOCOPY - 

Scripts for moving data folders

-----------------------------------------------------



robocopy \\marksws\myfiles \\centralserver\marksfiles

   /w:30 /r:13     --- Waits 30 seconds then retries upto 13 times ---



----------------------------

---- Does the same but will not kick off till 11pm - and if it has not finished by 05:30am it will kill itself



robocopy \\marksws\myfiles \\centralserver

\marksfiles /w:30 /r:13 /rh:2300-0530



-------------------------------------------------------

===================================

MSDB - Mail 

=======================================================

--Sometimes msdb grows cos of mail msg's stored in msdb

=======================================================

--mail message check--

---------------------------

use msdb 

go 

select * from sysmail_mailitems

--Stored Proc that deletes Database Mail items. 

--------------------------------

-- -----------------------------

use msdb 

go



exec sysmail_delete_mailitems_sp

-------------------------------------------------------









===================================

Active Session By User & IP Address 

===================================

SELECT

    B.login_name,

    A.client_net_address,

    NoOfConnections = COUNT(*)

FROM

    sys.dm_exec_connections A

		INNER JOIN sys.dm_exec_sessions B ON

			A.session_id = B.session_id

GROUP BY

    login_name,

    client_net_address

====================================================



==============================================================================

--- Trigger To check for anyone who Creates/Disables a Job in SQL server -----

==============================================================================

USE [msdb]

GO



/****** Object:  Trigger [dbo].[tr_SysJobs_enabled]    Script Date: 05/22/2013 10:42:53 ******/

SET ANSI_NULLS ON

GO



SET QUOTED_IDENTIFIER ON

GO



CREATE TRIGGER [dbo].[tr_SysJobs_enabled]  

ON [dbo].[sysjobs]  

FOR UPDATE AS  

----------------------------------------------------------------------------  

-- Object Type : Trigger  

-- Object Name : msdb..tr_SysJobs_enabled  

-- Description : trigger to email DBA team when a job is enabled or disabled  

-- Author :  Capita SQL DBA 

-- Date : 17/05/2013

----------------------------------------------------------------------------  

SET NOCOUNT ON  



DECLARE @UserName VARCHAR(50),  

@HostName VARCHAR(50),  

@JobName VARCHAR(100),  

@DeletedJobName VARCHAR(100),  

@New_Enabled INT,  

@Old_Enabled INT,  

@Bodytext VARCHAR(200),  

@SubjectText VARCHAR(200), 

@Servername VARCHAR(50) 



SELECT @UserName = SYSTEM_USER, @HostName = HOST_NAME()  

SELECT @New_Enabled = Enabled FROM Inserted  

SELECT @Old_Enabled = Enabled FROM Deleted  

SELECT @JobName = Name FROM Inserted  

SELECT @Servername = @@servername 



-- check if the enabled flag has been updated. 

IF @New_Enabled <> @Old_Enabled  

BEGIN  



  IF @New_Enabled = 1  

  BEGIN  

    SET @bodytext = 'User: '+@username+' from '+@hostname+

        ' ENABLED SQL Job ['+@jobname+'] at '+CONVERT(VARCHAR(20),GETDATE(),100)  

    SET @subjecttext = @Servername+' : ['+@jobname+

        '] has been ENABLED at '+CONVERT(VARCHAR(20),GETDATE(),100)  

  END  



  IF @New_Enabled = 0  

  BEGIN  

    SET @bodytext = 'User: '+@username+' from '+@hostname+

        ' DISABLED SQL Job ['+@jobname+'] at '+CONVERT(VARCHAR(20),GETDATE(),100)  

    SET @subjecttext = @Servername+' : ['+@jobname+

        '] has been DISABLED at '+CONVERT(VARCHAR(20),GETDATE(),100)  

  END  



  SET @subjecttext = 'SQL Job on ' + @subjecttext  



  -- send out alert email 

  EXEC msdb.dbo.sp_send_dbmail  

  @profile_name = 'SQL Server DBA', --<<< insert your Mail Profile here 

  @recipients = 'robert.knight@ventura-uk.com', --<<< insert your team email here 

  @body = @bodytext,  

  @subject = @subjecttext  



END 

GO

===================================================================================================

-----------------------Delete Bakup files from Disk------------------------------------------------

-------------------------------------

---Check the folder permissions or set this job to run with an administrator elevated Priviliges---

--- This script deletes .bak files older than 2 days to save on the Disk Space ---

--- Should Really be run by an administrator ------------------------------------------------------

---------------------------------------------------------------------------------------------------

set quoted_identifier off

go

declare @SQL varchar(max)

declare @runtime varchar(22)

select @runtime = convert(varchar(22),dateadd(dd,-2,getdate()),120) -- Parameter Passed is (dd,-2)



DECLARE DBNames CURSOR

READ_ONLY

FOR select name from sys.databases

--where name not in ('Master' , 'Model', 'msdb','tempdb') -- selects all databases not in this list

--------------------------

DECLARE @name sysname -- Loop through Database Names One By One 

OPEN DBNames

FETCH NEXT FROM DBNames INTO @name

WHILE (@@fetch_status <> -1)

BEGIN

IF (@@fetch_status <> -2) 

BEGIN  -- Deletes the files 

select @SQL = "EXECUTE master.dbo.xp_delete_file 0,N'F:\BACKUP\SystemDatabases\" +@name +"',N'bak', N'" + @runtime +"'"

exec (@SQL) 

-----------------------------------

select @SQL

END

FETCH NEXT FROM DBNames INTO @name

END

CLOSE DBNames

DEALLOCATE DBNames



GO

-----------------------------------





---Recovery Model---

--------------------

-------------------------------------------------

SELECT name, databasepropertyex (name,'Recovery')

from master..sysdatabases

-------------------------------------------------



--Remove Duplicate Records----

------------------------------



delete from MyTable where MyTableID in (

  select max(MyTableID)

  from MyTable

  group by Thing1, Thing2, Thing3

  having count(*) > 1

------------------------------------------



------------------------------------

---DUPLICATES-----------------------

Finds duplicate rows in the Data ---

------------------------------------



select afield1,count(afield1) from atable 

group by afield1 having count(afield1) > 1





-- Moving TEMPDB --- 

--Moving Tempdb to its own drive is necessary upon setting up a SQL server, not in all cases but in the main----

----------------------------------------------------------------------------------------------------------------

---Example here shows:

----------------------------------------------------------------------------------------------------------------

use master

go

alter database tempdb modify file (name=’tempdev’, filename=’T:\MSSQL\DATA\tempDB.MDF’, size = 1mb)

go

alter database tempdb modify file (name=’templog’, filename=’L:\MSSQL\LOGS\templog.LDF’, size = 1mb)

go

---------------------------------------------------------------------------------------------------------------

--Adding new files to Tempdb ---

-------------------------------------------------------------------------------------------------------------------------------

USE [master]

GO

ALTER DATABASE [tempdb] ADD FILE ( NAME = N’tempdev2', FILENAME = N’T:\MSSQL\DATA\tempdev2.ndf’ , SIZE = 10GB , FILEGROWTH = 0)

GO

--------------------------------------------------------------------------------------------------------------------------------





----------------------------------------------------------------------------

--Servers on the Network-----

log onto a production server and run this command from the CMD prompt ------

----------------------------------------------------------------------------

SQLCMD -L > c:\servers_filename.txt



------------------------------------

---- Bug Fix in SQL Server 2008 R2 ---- 

---Cannot Create Maintenence Plans --- 

Com + Class DTS Error..



Install the latest Service Pack and or try this:



Register the .DLL from the Command Line, both 32 - 64 are required



--------------------------------------------------------------------------------------------------

c:\windows\system32\regsvr32 "c:\Program Files\Microsoft SQL Server\100\DTS\Binn\dts.dll"

c:\windows\syswow64\regsvr32 "c:\Program Files (x86)\Microsoft SQL Server\100\DTS\Binn\dts.dll"

--------------------------------------------------------------------------------------------------



----SQL Server 2008----- 

----Memory Pressure Settings-----

----Upon Reciept of taking over a SQL Server Memory in SQL is setup to aquire the whole Memory on the server, 

----As a Best Practice use the below script to set the Max memory on the server for SQL to use the below script 

----shows to set SQL server to use a MAX of 30GB 



EXEC  sp_configure'Show Advanced Options',1;

GO

RECONFIGURE;

GO



EXEC  sp_configure'max server memory (MB)',30000;

GO

RECONFIGURE;

GO

 





************ PERFORM FIND on KEYWORD YOU ARE INTERESTED IN***********



**** DBCC When was the Last DBCC performed on the Database Server ****



---

-- exec master.dbo.sp_msforeachdb "DBCC CHECKDB([?]) WITH NO_INFOMSGS, ALL_ERRORMSGS"



CREATE TABLE #tempTotal

(

    DatabaseName varchar(255),

    Field VARCHAR(255),

    Value VARCHAR(255)

)

CREATE TABLE #temp

(

    ParentObject VARCHAR(255),

    Object VARCHAR(255),

    Field VARCHAR(255),

    Value VARCHAR(255)

)



EXECUTE sp_MSforeachdb '

INSERT INTO #temp EXEC(''DBCC DBINFO ( ''''?'''') WITH TABLERESULTS'')

INSERT INTO #tempTotal (Field, Value, DatabaseName)

SELECT Field, Value, ''?'' FROM #temp

TRUNCATE TABLE #temp';



;WITH cte as

(

    SELECT

        ROW_NUMBER() OVER(PARTITION BY DatabaseName, Field ORDER BY Value DESC) AS rn,

        DatabaseName,

        Value

    FROM #tempTotal t1

    WHERE (Field = 'dbi_DBCCLastKnownGood')

)

SELECT

    DatabaseName,

    Value as dbccLastKnownGood

FROM cte

WHERE (rn = 1)



DROP TABLE #temp

DROP TABLE #tempTotal

------------------------------------------------------------------













********** SQL Mail Setup *****************



/*  



----Setting up SQL Mail Profile on the SQL Server Robert Knight 13-05-2013

----

*/

/*  ******* Step One Enable Database Mail within SQL Server********** 

*/

USE master

GO

sp_configure 'show advanced options',1

GO

RECONFIGURE WITH OVERRIDE

GO

sp_configure 'Database Mail XPs',1

GO

RECONFIGURE 

GO



/*

Step 2 

*****Create a Mail Profile within the System*****

*/



USE msdb

GO

EXECUTE msdb.dbo.sysmail_add_profile_sp

@profile_name = 'SYS DBA',

@description = 'Profile for sending Automated DBA Notifications'

GO



/* 

Step 3

****** Setup Mail Variables and Parameters *****

*/



EXECUTE msdb.dbo.sysmail_add_account_sp

@account_name = 'SQLAlerts',

@description = 'Account for Automated DBA Notifications',

@email_address = 'dbateam@ventura-uk.com',

@display_name = 'SQL Alerts',

@mailserver_name = 'notes_hub.ventura-uk.com',

@port = 25

GO



/*

Step 4 

**** Add the Email profile to the Server ****

*/



EXECUTE msdb.dbo.sysmail_add_profileaccount_sp

@profile_name = 'SYS DBA',

@account_name = 'SQLAlerts',

@sequence_number = 1

GO



/*

Step 5 

*** Add the Profile and Agent info into the Server Registry ***

*/



USE msdb

GO

EXEC master.dbo.xp_instance_regwrite

N'HKEY_LOCAL_MACHINE',

N'SOFTWARE\Microsoft\MSSQLServer\SQLServerAgent',

N'UseDatabaseMail',

N'REG_DWORD', 1

EXEC master.dbo.xp_instance_regwrite

N'HKEY_LOCAL_MACHINE',

N'SOFTWARE\Microsoft\MSSQLServer\SQLServerAgent',

N'DatabaseMailProfile',

N'REG_SZ',

N'SYS DBA'



/*



*/









================================================================

sp_who



To check blocking, also "runnable" processes.

================================================================



kill 



To kill a process

================================================================



sp_monitor

To see cpu and disk activity

================================================================



sp_lock

To see locking

================================================================



select type, name from sys.sysobjects order by type, name

To see all objects in database



================================================================

BACKUP TIP



Try to perform backup to the local hard disk first, and copy backup file(s) to the tape later.

================================================================





Perform backup on multiple backup devices.



Perform backup on a physical disk array, so the more disks in array the more quickly the backup will be made.

================================================================





Perform backups during periods of low database access.



================================================================





Use full backup to minimize the time to restore databases.

================================================================



Use incremental (transaction log) backup to minimize the time to backup databases.

================================================================



Use differential backup instead of incremental backup when the users update the same data many times.

================================================================





Try to separate your database to different files and filegroups to backing up only appropriate file/filegroup.

================================================================



Use Windows NT Performance Monitor or Windows 2000 System Monitor to check a backup impact on the total system performance.

You can verify the following counters: SQL Server Backup Device: Device Throughput Bytes/sec to determine the throughput of specific backup devices, rather than the entire database backup or restore operation; SQL Server Databases: Backup/Restore Throughput/sec to monitor the throughput of the entire database backup or restore operation; PhysicalDisk: % Disk Time to monitors the percentage of time that the disk is busy with read/write activity; Physical Disk Object: Avg. Disk Queue Length to determine how many system requests on average are waiting for disk access.



================================================================



To decrease the backup operation's time consider backing up more often.

================================================================





Place a tape drive on another SCSI bus as disks or a CD-ROM drive.

The tape drives perform better if they have a dedicated SCSI bus for each tape drive used. 

================================================================





Use SQL Server 2005 snapshot backups for the very large databases.

================================================================

MORE DBA SURVIVAL TIPS





Here are a few checklists of activities that an efficient DBA should perform on a regular basis to make life easier and to ensure the reliability of data:



Main Checklist for things to do during the initial setup:



1.     Automate all possible jobs and maintenance plans on the server for things like database backups, integrity checks, automatic shrinking, transaction log backups, etc. You could do this by creating Maintenance Plans in SQL Server, which would automatically generate and schedule the required jobs. (For more details on Maintenance Plans, refer to Appendix A).







2.     Install SQL Mail on all your production servers and set it up to send you notifications on your email (or cell phone or pager - whatever is convenient).







3.     Through SQL Mail, set up email notifications for all the jobs and maintenance plans on the production server - for every database. Also set up email notifications for you to be notified in case of a severity alert - like file growing large and thus reducing disk space, etc.







4.     Always keep a script of the functional database schema in a secure location on the network. This comes in handy if you need to know the structure of the database in production or you need to recover a database, which does not have any backup left.







5.      Set the MSSQL and SQL Server Agent services to Auto-start when the server starts.



Monthly checklist:





1.      Make a list of all the sa passwords for each server and save it in a secure place.







2.      Make a list of all the passwords for each login created on the production boxes.







3.      Save the SQL Servers’ and Windows' configuration information in a secure place. This information is needed to rebuild an NT & SQL Server box in case of a disaster.







4.      Perform a test restore of a database backup. This is done in order to prepare for unforeseen situations.







5.      Save information about any changes made to a server - hardware or software.







6.      Maintain system logs in a secure fashion. Keep records of all service packs installed for both Microsoft Windows NT Server and Microsoft SQL Server. Keep records of network libraries used, the security mode, sa passwords and service accounts.







7.      Assess the steps in recovering from a disaster ahead of time on another server, and amend the steps in your Disaster Recovery Document, as necessary to suit your environment.







8.      Audit Database Access: You should periodically perform a review of who has access to your production databases and what type of rights they possess. Doing so can prevent unauthorized access to production data.



Daily Checklist:



Check the connectivity of each server over the network. You could do this by pinging the SQL servers twice a day or by clicking the server’s name in your Enterprise Manager and seeing if it is able to connect.





Check whether the services are running. For each server, go to its SQL Service Manager and check whether the SQL Server Agent and MSSQL Server services are running (showing a green light). If not, start those services. (You could also check these from the Control Panel or Enterprise Manager).





Check whether the scheduled tasks on the production servers are running normally. You could check this from the Enterprise Manager of each server or your email (if you have set up SQL Mail to notify you).





Check the hard disk space available on the SQL Servers. If system drives run low on space, they crash.





Check all the database and transaction log space on each server. If the database or transaction log space runs out, the transactions will fail.





Check NT event Logs for any error messages. SQL Server writes to the NT application log in case of application errors or SQL errors and also warns you before a problem becomes critical.





Check SQL Error Logs for any errors occurring within SQL Server. SQL Server warns you through these logs before the problem becomes critical. 

As needed Checklist:

Run disk defragmentation utilities: You should periodically run disk defragmentation utilities on your server's hard disks. A high degree of hard disk fragmentation can lead to decreased hard disk performance.  

Other Useful Tips:



While backing up or restoring databases manually from Query Analyzer using BACKUP or RESTORE commands, use the WITH STATS option. This option serves as a progress bar and displays the percentage of work done continuously.





Spread your backups across multiple backup devices residing on different hard disk drives. This lets SQL Server take advantage of parallel IO, and improves the backup and restore performance.





SQL Server 2005 lets you specify passwords for your backups. Use this feature effectively to prevent unauthorized access to backup files.





Consider implementing a combination of transaction log and differential database backups to reduce the time it takes to recover from a failure. This approach reduces the amount of transaction log that must be applied while restoring a database.





================================================================

Defragment All Indexes in a Database



DECLARE @TableName sysname

DECLARE @indid int

DECLARE cur_tblfetch CURSOR FOR

SELECT table_name FROM information_schema.tables WHERE table_type = 'base table'

OPEN cur_tblfetch

FETCH NEXT FROM cur_tblfetch INTO @TableName

WHILE @@FETCH_STATUS = 0

BEGIN 

DECLARE cur_indfetch CURSOR FOR

SELECT indid FROM sys.sysindexes WHERE id = OBJECT_ID (@TableName) and keycnt > 0

OPEN cur_indfetch

FETCH NEXT FROM cur_indfetch INTO @indid

WHILE @@FETCH_STATUS = 0

BEGIN 

  SELECT 'Derfagmenting index_id = ' + convert(char(3), @indid) +

    'of the ' + rtrim(@TableName) + ' table'

  IF @indid <> 255 DBCC INDEXDEFRAG (0, @TableName, @indid)

  FETCH NEXT FROM cur_indfetch INTO @indid

END

CLOSE cur_indfetch

DEALLOCATE cur_indfetch

  FETCH NEXT FROM cur_tblfetch INTO @TableName

END

CLOSE cur_tblfetch

DEALLOCATE cur_tblfetch

====================================================================

--------------------------------------------------------------------------------



DTSRUN.EXE is the command line utility that lets you execute DTS packages. I use it regularly to scehdule DTS packages or run them from batch files. The basic syntax is something like: 

DTSRUN /S ServerName /N PackageName /E

You provide it the server name and package name and use the /E to have it use a trusted connection and it will run the package. You can also use DTSRUN to run packages stored in a structured storage file: 



DTSRUN /F FileName /N PackageName /E

A strucuted storage file can have many DTS packages stored in it thus you need to provide the package name also. The other switch we're interested in is the /!X switch which tells DTSRUN not to execute the package. And as it turns out, if you provide both the structured storage file name and the SQL Server name, DTSRUN will save a copy of the DTS package in the structured storage file. That syntax looks something like this: 



DTSRUN.EXE /S ServerName /E /N PackageName /F FileName /!X

Keep in mind that every time you run this statement it will append your package to the structured storage file so its probably a good idea to reset the file each time. Knowing this I constructured a little script to extract all the packages to a structured storage file. It looks something like this: 



DECLARE @TARGETDIR varchar(1000)

SET 	@TARGETDIR = 'C:\DTSTest\'



SELECT	distinct  

	'DTSRUN.EXE /S '

	+ CONVERT(varchar(200), SERVERPROPERTY('servername')) 

	+ ' /E ' 

	+ ' /N '

	+ '"' + name  + '"'

	+ ' /F '

	+ '"' + @TARGETDIR + name + '.dts"'

	+ ' /!X'

FROM	msdb.dbo.sysdtspackages P



CommandLine

--------------------------------------------------------------------------------------

DTSRUN.EXE /S L30 /E /N "Import Snitz #2" /F "C:\DTSTest\Import Snitz #2.dts" /!X

DTSRUN.EXE /S L30 /E /N "Import Snitz Data" /F "C:\DTSTest\Import Snitz Data.dts" /!X

. . . .

DTSRUN.EXE /S L30 /E /N "Script" /F "C:\DTSTest\Script.dts" /!X

This script creates the DTSRUN statements. I just copy these into a batch file and then run the batch file. You could easily create a cursor around this and run each statement through xp_cmdshell. 



======================================================

For Each  Table



sp_MSforeachtable @command1="print '?' dbcc checktable ('?')" 



=======================================================

For Each Database



EXEC sp_Msforeachdb "DBCC checkdb ('?')"  

 



=======================================================

Do Something on Each Table





EXEC ForEachUserTable @dbname = 'pubs',

                      @str = "DBCC CHECKTABLE ('?')"





IF OBJECT_ID('ForEachUserTable') IS NOT NULL DROP PROC ForEachUserTable

GO



CREATE PROCEDURE ForEachUserTable (

  @dbname sysname = null,

  @str sysname

)

AS

  DECLARE @execstr nvarchar(255)

  SET NOCOUNT ON

  IF @dbname IS NULL SELECT @dbname = DB_NAME()

  SELECT @execstr = 'EXEC ' + @dbname + '..sp_MSforeachtable @command1="' + @str + '"'

  EXEC(@execstr)

GO

=====================================================

AUTOMATIC EXECUTION OF STORED PROCEDURE ON STARTUP



This is the example to set the startup option for the SPabc stored procedure in the master database:



USE master

EXEC sp_procoption 'SPabc', 'startup', 'true'



 





========================================================

Example Shrinking the Transaction Log



Here is an example how boths steps can be performed:



Database is in FULL Recovery Mode



# For this example we switch to FULL Mode

USE master

ALTER DATABASE Curia SET RECOVERY FULL;

GO

The command(s) completed successfully.



# Add logical Devices for the Backup (The directories must exist!)

EXEC sp_addumpdevice 'disk', 'curia_dat',

'C:\Program Files\Microsoft SQL Server\MSSQL\BACKUP\curia_dat.dat'

GO

(1 row(s) affected)

'Disk' device added.



EXEC sp_addumpdevice 'disk', 'curia_log',

'C:\Program Files\Microsoft SQL Server\MSSQL\BACKUP\curia_log.dat'

GO

(1 row(s) affected)

'Disk' device added.



# Create a Backup before Truncating / Shrinking

BACKUP DATABASE Curia TO curia_dat

GO

Processed 26392 pages for database 'Curia', file 'MigrationBasisplus_Data' on file 9.

Processed 1 pages for database 'Curia', file 'MigrationBasisplus_Log' on file 9.

BACKUP DATABASE successfully processed 26393 pages in 9.756 seconds (22.161 MB/sec).



BACKUP LOG Curia TO curia_log

GO

Processed 1 pages for database 'Curia', file 'MigrationBasisplus_Log' on file 5.

BACKUP LOG successfully processed 1 pages in 0.065 seconds (0.039 MB/sec).



# Truncate the Transaction Log

BACKUP LOG Curia WITH TRUNCATE_ONLY

GO

The command(s) completed successfully.



# Drop logical Devices

sp_dropdevice 'curia_dat'

GO

Device dropped.



sp_dropdevice 'curia_log'

GO

Device dropped.



# Get the Name of the Transaction Log

USE curia

SELECT name FROM dbo.sysfiles

GO



# Shrink the physical Size of the Transaction Log to 20MB

USE curia

DBCC SHRINKFILE (MigrationBasisplus_Log, 20)

GO



Database is in SIMPLE Recovery Mode



# For this example we switch to SIMPLE Mode

USE master

ALTER DATABASE Curia SET RECOVERY SIMPLE;

GO

The command(s) completed successfully.



# Add logical Device for the Backup (The directories must exist!)

EXEC sp_addumpdevice 'disk', 'curia_dat',

'C:\Program Files\Microsoft SQL Server\MSSQL\BACKUP\curia_dat.dat'

GO

(1 row(s) affected)

'Disk' device added.



# Create a Backup before Truncating / Shrinking

BACKUP DATABASE Curia TO curia_dat

GO

Processed 26392 pages for database 'Curia', file 'MigrationBasisplus_Data' on file 9.

Processed 1 pages for database 'Curia', file 'MigrationBasisplus_Log' on file 9.

BACKUP DATABASE successfully processed 26393 pages in 9.756 seconds (22.161 MB/sec).



# Truncate the Transaction Log

BACKUP LOG Curia WITH TRUNCATE_ONLY

GO

The command(s) completed successfully.



# Drop logical Device

sp_dropdevice 'curia_dat'

GO

Device dropped.



# Get the Name of the Transaction Log

USE curia

SELECT name FROM dbo.sysfiles

GO

The command(s) completed successfully.



# Shrink the physical Size of the Transaction Log to 20MB

USE curia

DBCC SHRINKFILE (MigrationBasisplus_Log, 20)

GO



========================================================

DATABASE TRIGGER  Example



--Create a database trigger that will prevent dropped or altered tables

USE AdventureWorks

GO



--Create test table

IF OBJECT_ID('dbo.TestDrop') IS NOT NULL

DROP TABLE dbo.TestDrop

GO



CREATE TABLE dbo.TestDrop

(

strColumn1 CHAR(10)

)

GO



--Create trigger 

IF OBJECT_ID('DDL_DROP_ALTER_TABLE','TR') IS NOT NULL

BEGIN

DROP TRIGGER DDL_DROP_ALTER_TABLE ON DATABASE

END

GO



CREATE TRIGGER DDL_DROP_ALTER_TABLE 

ON DATABASE 

FOR DROP_TABLE 

AS 

PRINT 'Please contact the DBA in order to drop or alter tables'

ROLLBACK

GO



--Test Trigger on drop

PRINT 'Drop Table Test'

DROP TABLE dbo.TestDrop

GO



--Clean up AdventureWorks Database

DROP TRIGGER DDL_DROP_ALTER_TABLE ON DATABASE

DROP TABLE dbo.TestDrop





========================================================

Login Setup Script



USE Northwind

GO

sp_addlogin @loginame = 'Harmony', @passwd = 'Harmony', @defdb = 'Northwind'

GO

sp_grantdbaccess 'Harmony'

GO

sp_addrole 'Masters'

GO

sp_addrolemember 'Masters', 'Harmony'

GO

GRANT SELECT ON Employees TO Masters

GO



========================================================

HIDE SYSTEM DATABASES and OBJECTS IN ENTERPRISE MANAGER



1. Run Enterprise Manager.

2. Right-click the server icon and select 'Edit SQL Server Registration properties'.

3. To show system databases and system objects check 'Show system databases and system objects'.

To hide system databases and system objects uncheck 'Show system databases and system objects'.







========================================================

SQL Server Batch Utility (osql)



The utility osql is a command line tool to run batches. For example you can create the CREDIT database as follows:



osql /E /S<ServerName> /n /i creabase.sql >> credit.log



/* 

**  CREABASE.SQL

**

**  Drop and Recreate the credit database.

*/

PRINT 'Begin CREABASE.SQL'

GO

USE master

SET nocount ON

GO

IF db_id('credit') IS NOT NULL 

   DROP DATABASE credit

GO

CREATE DATABASE [credit]  

   ON PRIMARY (NAME = N'credit_Data', 

      FILENAME = N'E:\MSSQL\Data\credit_Data.MDF', 

               SIZE = 50, 

               FILEGROWTH = 10%) 

   LOG ON (NAME = N'credit_Log', 

      FILENAME = N'E:\MSSQL\Data\credit_Log.LDF', 

           SIZE = 1, 

           FILEGROWTH = 10%)

GO

ALTER DATABASE credit

   ADD FILEGROUP CreditTablesFG

GO

ALTER DATABASE credit

   ADD FILEGROUP CreditIndexesFG

GO

ALTER DATABASE credit

   ADD FILE (

      NAME = CreditTables,

      FILENAME = 'E:\MSSQL\Data\CreditTables.ndf',

      SIZE = 8MB,

      MAXSIZE = UNLIMITED,

      FILEGROWTH = 50MB )

   TO FILEGROUP CreditTablesFG

ALTER DATABASE credit

   ADD FILE (

      NAME = CreditIndexes,

      FILENAME = 'E:\MSSQL\Data\CreditIndexes.ndf',

      SIZE = 8MB,

      MAXSIZE = UNLIMITED,

      FILEGROWTH = 50MB )

   TO FILEGROUP CreditIndexesFG

GO

PRINT ' '

IF db_id('credit') IS NOT NULL

   PRINT 'CREATED DATABASE "credit"'

ELSE

   PRINT 'CREATE DATABASE "credit" FAILED'

PRINT ' '

GO

osql -S localhost -U zahn -P soladur -n -i Sample_Script2.sql

USE Northwind

IF EXISTS (SELECT * FROM sys.sysobjects WHERE type = 'U' AND name = 'Sample1')

	DROP TABLE sample1

IF EXISTS (SELECT * FROM sys.sysobjects WHERE type = 'V' AND name = 'Sample_View')

	DROP VIEW Sample_View

GO

CREATE TABLE Sample1

	      (

		cust_no int      NOT NULL,

		fname   char(10) NOT NULL,

		lname   char(15) NOT NULL

	      )

GO

CREATE VIEW Sample_View

  AS

  SELECT cust_no, lname FROM Sample1

GO

INSERT Sample1 VALUES ( 100, 'Adam'  , 'Barr'   )

INSERT Sample1 VALUES ( 200, 'John'  , 'Chen' )

INSERT Sample1 VALUES ( 300, 'Cindy' , 'Durkin' )

INSERT Sample1 VALUES ( 400, 'Roger' , 'Harui'  )

INSERT Sample1 VALUES ( 500, 'Ryan'  , 'LaBrie' )

SELECT * FROM Sample_View





========================================================

Connect to ORACLE Database



Perform a distributed query to retrieve information from the EMP table on Oracle 9.2.0 usind MAG1 as the TNSNAMES.ORA connection string.



1. Create the linked Server



Specify Remote Login/Password (system/manager) in Linked Server Properties.



EXEC sp_addlinkedserver

  @server = 'MAG1',

  @srvproduct = 'Oracle 9.2.0',

  @provider = 'MSDAORA',

  @datasrc = 'MAG1'

GO



2. Start Distributed Query using the SQL Pass Trough Function OPENQUERY



SELECT * FROM OPENQUERY

(MAG1,'SELECT * FROM scott.emp')

GO



=============================================================

Change a property



USE master

EXEC sp_dboption 'ClassNorthwind', 'auto create statistics', 'TRUE'

=============================================================

Create a Database



USE master



/*  Drop the ClassNorthwind Database if it already exists  */

IF DB_ID('ClassNorthwind') IS NOT NULL

BEGIN

    DROP DATABASE ClassNorthwind

END



/*  Create the Database  */

CREATE DATABASE ClassNorthwind ON PRIMARY

 (

  NAME = ClassNorthwind_SYS,

  FILENAME = 'C:\ClassNorthwind_SYS.mdf',

  SIZE = 5MB,

  MAXSIZE = 100MB,

  FILEGROWTH=10%

  )

LOG ON

  (

  NAME = ClassNorthwind_LOG,

  FILENAME = 'C:\ClassNorthwind_LOG.ldf',

  SIZE = 15MB,

  MAXSIZE = 40MB,

  FILEGROWTH = 10%

  )



/* Create additional Filegroups */

ALTER DATABASE ClassNorthwind

   ADD FILEGROUP TAB



ALTER DATABASE ClassNorthwind

   ADD FILEGROUP IDX



ALTER DATABASE ClassNorthwind

   ADD FILE (

      NAME = ClassNorthwind_TAB01,

      FILENAME = 'C:\ClassNorthwind_TAB01.ndf',

      SIZE = 1MB,

      MAXSIZE = UNLIMITED,

      FILEGROWTH = 50MB )

   TO FILEGROUP TAB

ALTER DATABASE ClassNorthwind

   ADD FILE (

      NAME = ClassNorthwind_IDX01,

      FILENAME = 'C:\ClassNorthwind_IDX01.ndf',

      SIZE = 1MB,

      MAXSIZE = UNLIMITED,

      FILEGROWTH = 50MB )

   TO FILEGROUP IDX



/* Alter Default Filegroup */

ALTER DATABASE ClassNorthwind

    MODIFY FILEGROUP [TAB] DEFAULT



GO

=============================================================

Information on Databases



USE ClassNorthwind



dbcc sqlperf (logspace)

sp_helpfilegroup [TAB]



EXEC sp_spaceused '<table_name>'

=============================================================

Data Structures



All Databases have a primary data file (.MDF) and one or more Transaction log files (.LDF) 

A Database can have secondary data files (.NDF) 

Data is stored in 8KB blocks = Pages 

Rows cannot span Pages, thus the maximum amount of data in a single row is 8KB 

Extents are 8 contiguous Pages = 8x8 = 64KB 

Extents



Mixed Extents = contains data of two or more tables 

Uniform Extents = contains data of one single table 

Secial Pages (in first extent of each file as mixed extent)



File Header Page: File Attributs 

Page Free Space (PFS): Free Space in Page 

Global Allocation Map (GAM): Location of free Pages 

Secondary Global Allocation Map (SGAM) 

Index Allcation Map (IAM): Information about Extents that a Table or Index uses. 

Data Page: Normal Row Data other than text, ntext, image 

Text/Image Page: BLOBs 

Index Page: Index Structures 

Database Recovery Model



SIMPLE: Transaction Log is overwritten when full 

FULL: Transaction Log must be backed up 

alter database ClassNorthwind set recovery simple

alter database ClassNorthwind set recovery full

=============================================================

Check Extents, Pages



dbcc traceon(3604) /* Output to Screen */

dbcc extentinfo (ClassNorthwind)

dbcc page (ClassNorthwind,1,75)   /* 1=FileId, 75=PageId */

=============================================================

Traceflags



Trace flags are used to customize certain characteristics controlling how Microsoft® SQL Server™ operates. Trace flags remain enabled in the server until disabled by executing a DBCC TRACEOFF statement. New connections into the server do not see any trace flags until a DBCC TRACEON statement is issued. Then, the connection will see all trace flags currently enabled in the server, even those enabled by another connection.

=============================================================

Backup a Database



osql -S <server> -U <db_user> -P <db_password> -i backup.sql



USE master

EXEC sp_dropdevice 'curia_dat'

EXEC sp_dropdevice 'curia_log'

EXEC sp_addumpdevice 'disk', 'curia_dat',

'C:\Program Files\Microsoft SQL Server\MSSQL\BACKUP\curia_dat.dat'

EXEC sp_addumpdevice 'disk', 'curia_log',

'C:\Program Files\Microsoft SQL Server\MSSQL\BACKUP\curia_log.dat'

BACKUP DATABASE Curia TO curia_dat

BACKUP LOG Curia WITH TRUNCATE_ONLY

GO



Device dropped.

Device dropped.

(1 row affected)

'Disk' device added.

(1 row affected)

'Disk' device added.

Processed 26392 pages for database 'Curia', file 'MigrationBasisplus_Data'

Processed 1 pages for database 'Curia', file 'MigrationBasisplus_Log' on file 3.

BACKUP DATABASE successfully processed 26393 pages in 9.719 seconds (22.245 MB/sec).

=============================================================

Restore a Database



osql -S <server> -U <db_user> -P <db_password> -i restore.sql



USE master

RESTORE DATABASE Credit

FROM DISK = 'C:\CreditDB.BAK'

WITH REPLACE

GO



Processed 112 pages for database 'Credit', file 'credit_Data' on file 1.

Processed 984 pages for database 'Credit', file 'CreditTables' on file 1.

Processed 144 pages for database 'Credit', file 'CreditIndexes' on file 1.

Processed 1 pages for database 'Credit', file 'credit_Log' on file 1.

RESTORE DATABASE successfully processed 1241 pages in 2.408 seconds (4.220 MB/sec)

===================================================================

From Query Analyzer you can use the WITH MOVE option:



RESTORE DATABASE TestDB 

   FROM DISK = 'c:\Northwind.bak'

   WITH MOVE 'Northwind' TO 'c:\test\testdb.mdf',

   MOVE 'Northwind_log' TO 'c:\test\testdb.ldf'



====================================================================

STORE IMAGES ON SQL SERVER



We have to use the image datatype.To insert images we can use textcopy.exe, which is a utility to input or output image data into a table. It can be found in the Binn Directory of SQL Server installation. Of course, special functions can also be used to input data using the Text Functions and Statements in SQL Server, i.e. READTEXT, WRITETEXT, PTRVALID. There is a BII (Bulk Insert Image) utility in SQL Server 2005 which is for bulk insert. We can also use ADO 2.6 stream object. 





====================================================================

Rebuild All Indexes in a Database



EXEC RebuildAllIndexes 'pubs', 70





IF OBJECT_ID('RebuildAllIndexes') IS NOT NULL DROP PROC RebuildAllIndexes

GO



CREATE PROCEDURE RebuildAllIndexes (

  @dbname sysname = null,

  @fillfactor tinyint = null

)

AS

  DECLARE @execstr nvarchar(255)

  SET NOCOUNT ON

  IF @dbname IS NULL SELECT @dbname = DB_NAME()

  IF @fillfactor IS NULL

    SELECT @execstr = 'EXEC ' + @dbname + '..sp_MSforeachtable @command1="print ''?'' DBCC DBREINDEX (''?'')"'

  ELSE

    SELECT @execstr = 'EXEC ' + @dbname + '..sp_MSforeachtable @command1="print ''?'' DBCC DBREINDEX (''?'','''',' + str(@fillfactor) + ')"'

  EXEC(@execstr)

GO

====================================================================

IDENTITY COLUMN SEED INCREMENT SET



CREATE TABLE IdentityExample

( col1 INT IDENTITY

, col2 INT )

GO



INSERT IdentityExample (col2) SELECT 1

INSERT IdentityExample (col2) SELECT 3

INSERT IdentityExample (col2) SELECT 4

GO

Now,if you need to manually insert a value of '0' for col1,you may need to do:



SET IDENTITY_INSERT IdentityExample ON

INSERT IdentityExample (col1,col2 ) SELECT 0,2

SET IDENTITY_INSERT IdentityExample OFF

GO



You can also use DBCC CHECKIDENT to manually reseed the identity value.An example would be: 



USE pubs

GO

DBCC CHECKIDENT (jobs, RESEED, 30)

GO







====================================================================

Verify the sys.sysindexes Table



/*

**  Create a nonclustered index on the CustomerID column

**  in the Orders table of the ClassNorthwind database.

**

**  This script checks for the existance of the

**  Orders_Customers_link index.

**  If it exists we will drop it first then create it.

*/

USE ClassNorthwind

SET NOCOUNT ON

GO



/*

**  If the objects already exist (i.e. if this is a rebuild), drop them.

*/

IF EXISTS (SELECT name FROM sys.sysindexes WHERE name = 'Orders_Customers_link')

    DROP INDEX  Orders.Orders_Customers_link

GO





/*  Create the Index with a FILLFACTOR of 75  */

CREATE  NONCLUSTERED INDEX Orders_Customers_link ON Orders(CustomerID)

    WITH FILLFACTOR = 75

GO



SET NOCOUNT OFF

GO



/*

**  This script queries the sys.sysindexes system table.

**  It joins to the sys.sysobjects table to get the table names.

**  It selects only the user defined tables (those with

**  an id greater than 100.)

*/



USE ClassNorthwind

GO



SELECT t.name AS [Table Name], i.name AS [Index Name], i.*

  FROM sys.sysobjects AS t JOIN sys.sysindexes AS i ON t.id = i.id

 WHERE t.id > 100

ORDER BY t.name



SELECT t.name AS [Table Name], i.name AS [Index Name], i.*

  FROM sys.sysobjects AS t JOIN sys.sysindexes AS i ON t.id = i.id

 WHERE i.name = 'Orders_Customers_link'



TableName = Orders

IndexName = Orders_Customers_link

id = 869578136

indid = 3

minlen = 19

keycnt = 2

groupid = 2

dpages = 4

reserved = 6

used = 6

rowcnt = 830

xmaxlen = 36

maxirow = 42

OrigFillFactor = 75

FirstIAM = 0x7E0000000300



Full Table Scan



Lookup sys.sysindexes Table for given Table



INDID = 0, FirstIAM points to IAM



Lookup Extents with BitMap = 1 for this Table in IAM



Read all Extents on Disk, Rows are returned unsorted



Non Clustered Index Read



Lookup sys.sysindexes Table for given Table



INDID = 2 ... 254, read ROOT  column for Root Index to find Non-Leaf Level of Non Clustered Index



Lookup RID (RowId) in Leaf Level (Key Values). Each RID consists of File-ID, Page-No, Row-No (4:706:02)



Read only those Rows from Heap which are needed.



Clustered Index Read



Lookup sys.sysindexes Table for given Table



INDID = 1, read ROOT  column for Root Index to find Non-Leaf Level of Clustered Index



Read needed Leaf Level Rows. The data rows of a clustered index are sorted and stored in a sequential order based on their clustered key.



Clustered Index with Non Clustered Index Read



When a nonclustered index is added to a table that already has a clustered index, the row locator of each nonclustered index contains the clustered key index value for the row.



Lookup sys.sysindexes Table for given Table



INDID = 2 ... 254, read ROOT  column for Root Index to find Non-Leaf Level of Non Clustered Index



Lookup Clustered Key Value in Leaf Level of Non-clustered Index



Lookup Root Index to find Non-Leaf Level of Clustered Index



Read needed Leaf Level Rows. The data rows of a clustered index are sorted and stored in a sequential order based on their clustered key.



Page Splits in an Index



Occurs if data page or index page does not have enough room to accommodate the data, a new page is added in a process known as a page split.



 Approximately half of the data remains on the old page and the other half is moved to the new page.



Page Splits do not occur in a Heap



Forwarding Pointers handles updates to a row in a heap which needs more room than is currently available on that page. The row is moved to a new data page.



The row leaves a forwarding pointer in its original location.



Determining Selectitivity



High Selectivity: Low Value in % for Number of Rows meeting criteria / Total number of Rows in Table (e.g. 5%)

Low Selectivity: High Value in % for Number of Rows meeting criteria / Total number of Rows in Table (e.g. 90%)



Density is another concept for measuring the selectivity:



High Selectivity = Low Density



Low Selectivity = High Density



Determine Table Structures (e.g. tablename = 'member')



Number of Rows



EXEC sp_spaceused 'member'

10'000



Displays fragmentation information for the data and indexes of the specified table



DBCC SHOWCONTIG ('member')



DBCC SHOWCONTIG scanning 'member' table...

Table: 'member' (2025058250); index ID: 0, database ID: 9

TABLE level scan performed.

- Pages Scanned................................: 145

- Extents Scanned..............................: 19

- Extent Switches..............................: 18

- Avg. Pages per Extent........................: 7.6

- Scan Density [Best Count:Actual Count].......: 100.00% [19:19]

- Extent Scan Fragmentation ...................: 0.00%

- Avg. Bytes Free per Page.....................: 95.6

- Avg. Page Density (full).....................: 98.82%



Number of Rows per Page



= Number of Rows / Pages Scanned = 10'000 / 145 = 68



Number of Extens



Extent Switches = 18



Number of Indexes



SELECT * FROM sys.sysindexes WHERE id = OBJECT_ID('member')



Number of clustered Index Pages (sys.sysindexes: used)



/* create a clustered index on the member table and note the changes */

CREATE UNIQUE CLUSTERED INDEX mem_no_CL ON member (member_no)

SELECT * FROM sys.sysindexes WHERE id = OBJECT_ID('member')



used: 147



Number of data pages in the clustered index (sys.sysindexes: dpages)



dpages = 145



Number of non-data pages in the clustered index (used - dpages)



used - dpages = 147 - 145 = 2



 Number of pages in non-clustered index (used for index: indid = 2)



/* Now create a nonclustered index and note the changes */

CREATE NONCLUSTERED INDEX indx_fname ON member(firstname)

SELECT * FROM sys.sysindexes WHERE id = OBJECT_ID('member')



used: 35



Number of pages in the leaf level for non-clustered index (dpages for index: indid = 2)



dpages: 33



Approximate number of rows per leaf page for non-clustered index



# rows in table/# leaf-level pages = 10'000 / 33 = 303



Optimizer Statistics



Can be created on indexes and on Table Columns



Sampling Statistics is randomly selecting data pages from a table



FULLSCAN gathers all data



Statistics are stored in the statblob column of the sys.sysindexes system table



Usually Statistics are collected automatically (see: Database Options, Auto create statistics)



Manually Creating Statistics



Can be useful when you have a column that may not benefit from an index, but statistics on that column may be useful for creating more optimal execution plans. Having statistics on those columns eliminates the overhead of an index.



SET ClassNorthwind

GO



CREATE STATISTICS ST_Company

   ON Customers (CompanyName, ContactName)

   WITH SAMPLE 50 PERCENT

GO



CREATE STATISTICS ST_Contact

   ON Customers (ContactName)

   WITH FULLSCAN

GO

SELECT * FROM sys.sysindexes WHERE id = OBJECT_ID('Customers')

GO

DROP STATISTICS Customers.ST_Contact

GO

DROP STATISTICS Customers.ST_Company

GO



Create Statistics for whole Database



Creates single-column statistics for all eligible columns for all user tables in the current database. The Stored Procedure index_cleanup is used because there is no sp_dropstats.



USE ClassNorthwind

GO

/* Remove Statistics from each Table in the database */

EXEC index_cleanup Categories

EXEC index_cleanup CustomerCustomerDemo

EXEC index_cleanup CustomerDemographics

EXEC index_cleanup Customers

EXEC index_cleanup Employees

EXEC index_cleanup EmployeeTerritories

EXEC index_cleanup [Order Details]

EXEC index_cleanup Orders

EXEC index_cleanup Products

EXEC index_cleanup Region

EXEC index_cleanup Shippers

EXEC index_cleanup Suppliers

EXEC index_cleanup Territories

GO

/* Create Statistics */

sp_createstats



/* Show created statistics*/

sp_helpstats Employees



The created statistic has the same name as the column on which it is created. Computed columns and columns of the ntext, text, or image data types cannot be specified as statistics columns.



View Index Statistics and evaluating Index Selectivity



/* Cleanup Statistics */

EXEC index_cleanup member



/* Create UNIQUE index */

CREATE UNIQUE INDEX indx_member_no ON member (member_no)

GO

/* View Index Statistics and evaluating Index Selectivity */

DBCC SHOW_STATISTICS (member,indx_member_no)



Rows = 10000

Density = 9.9.E-5 (Very selective, due to UNIQUE index on column)

All Density = 9.9.E-5



Density: [ 0 ... 1 ], 0 = High Selectivity, 1 = Low Selectivity 

All Density: Over more columns 

=================================================================



Check All Tables in a Database with dbcheck





EXEC CheckAllTables 'pubs'

*/



IF OBJECT_ID('CheckAllTables') IS NOT NULL DROP PROC CheckAllTables

GO



CREATE PROCEDURE CheckAllTables (

  @dbname sysname = null

)

AS

  DECLARE @execstr nvarchar(255)

  SET NOCOUNT ON

  IF @dbname IS NULL SELECT @dbname = DB_NAME()

  SELECT @execstr = 'EXEC ' + @dbname + '..sp_MSforeachtable @command1="print ''?'' DBCC CHECKTABLE (''?'')"'

  EXEC(@execstr)

GO

==================================================================

ADD a COLUMN to a TABLE 



declare @tablename nvarchar(255)

declare @columnname nvarchar(255)

declare @datatype nvarchar(255)

declare @datalen int



set @tablename = 'TableX'

set @columnname = 'ColumnA'



select

        @datatype = c.name , @datalen = a.length

from

        syscolumns a,   sys.sysobjects b,   systypes c

where

        a.id = b.id and

        b.xtype = 'U' and

        a.xtype = c.xtype and

        b.name = @tablename and

        a.name = @columnname



/* if @datatype IS NULL so column is not exist */

if @datatype is NULL

begin

        /* if select comment has no row ... */

        -- execute an alter table comment

        exec sp_executesql N'ALTER TABLE TableX ADD ColumnA VARCHAR(20)

NULL' , N''

end

else

begin

        -- see the result

        select @columnname as col,@datatype as data,@datalen as datalen

End





==================================================================

ADD CUSTOM ERROR MESSAGES - RAISEERROR



ONLY members of the sysadmin and serveradmin fixed server roles can execute the sp_addmessage system stored procedure.



This is the example:



USE master

EXEC sp_addmessage @msgnum = 50001,

                   @severity = 18,

                   @msgtext = 'User defined error msg'



 





====================================================

COLUMN names (columnnames) for a table - table schema





SELECT

    

     [Column Name] = left (c.name, 30), 

[Data Type] =   left ( t.name, 15),

[Byte Size] =  c.length --, 

-- [NULLABLE] = CASE c.isnullable WHEN 1 THEN 'YES' ELSE 'NO' END, 

--   CASE COLUMNPROPERTY(c.id, c.name, 'IsIdentity') WHEN 1 THEN 'IDENTITY' ELSE '' END

FROM syscolumns c

JOIN systypes t  

     ON c.xtype = t.xtype and c.xusertype = t.xusertype

WHERE id = object_id('TableX')          --   SET TABLE NAME HERE

ORDER by colorder







===================================================================

Better Version of sp_lock



EXEC sp_lock2





USE MASTER

GO

IF OBJECT_ID('sp_lock2') IS NOT NULL DROP PROC sp_lock2

GO

CREATE PROCEDURE sp_lock2

@spid1 int = NULL,      /* server process id to check for locks */

@spid2 int = NULL       /* other process id to check for locks */

as



set nocount on

/*

** Show the locks for both parameters.

*/

declare @objid int,

   @indid int,

   @dbid int,

   @string Nvarchar(255)



CREATE TABLE #locktable

   (

   spid       smallint

   ,loginname nvarchar(20)

   ,hostname  nvarchar(30)

   ,dbid      int

   ,dbname    nvarchar(20)

   ,ObjOwner  nvarchar(128)

   ,objId     int

   ,ObjName   nvarchar(128)

   ,IndId     int

   ,IndName   nvarchar(128)

   ,Type      nvarchar(4)

   ,Resource  nvarchar(16)

   ,Mode      nvarchar(8)

   ,Status    nvarchar(5)

   )



if @spid1 is not NULL

begin

   INSERT #locktable

      (

      spid

      ,loginname

      ,hostname

      ,dbid

      ,dbname

      ,ObjOwner

      ,objId

      ,ObjName

      ,IndId

      ,IndName

      ,Type

      ,Resource

      ,Mode

      ,Status

      )

   select convert (smallint, l.req_spid)

      ,coalesce(substring (s.loginame, 1, 20),'')

      ,coalesce(substring (s.hostname, 1, 30),'')

      ,l.rsc_dbid

      ,substring (db_name(l.rsc_dbid), 1, 20)

      ,''

      ,l.rsc_objid

      ,''

      ,l.rsc_indid

      ,''

      ,substring (v.name, 1, 4)

      ,substring (l.rsc_text, 1, 16)

      ,substring (u.name, 1, 8)

      ,substring (x.name, 1, 5)

   from master.dbo.syslockinfo l,

      master.dbo.spt_values v,

      master.dbo.spt_values x,

      master.dbo.spt_values u,

      master.dbo.sysprocesses s

   where l.rsc_type = v.number

   and   v.type = 'LR'

   and   l.req_status = x.number

   and   x.type = 'LS'

   and   l.req_mode + 1 = u.number

   and   u.type = 'L'

   and   req_spid in (@spid1, @spid2)

   and   req_spid = s.spid

end

/*

** No parameters, so show all the locks.

*/

else

begin

   INSERT #locktable

      (

      spid

      ,loginname

      ,hostname

      ,dbid

      ,dbname

      ,ObjOwner

      ,objId

      ,ObjName

      ,IndId

      ,IndName

      ,Type

      ,Resource

      ,Mode

      ,Status

      )

   select convert (smallint, l.req_spid)

      ,coalesce(substring (s.loginame, 1, 20),'')

      ,coalesce(substring (s.hostname, 1, 30),'')

      ,l.rsc_dbid

      ,substring (db_name(l.rsc_dbid), 1, 20)

      ,''

      ,l.rsc_objid

      ,''

      ,l.rsc_indid

      ,''

      ,substring (v.name, 1, 4)

      ,substring (l.rsc_text, 1, 16)

      ,substring (u.name, 1, 8)

      ,substring (x.name, 1, 5)

   from master.dbo.syslockinfo l,

      master.dbo.spt_values v,

      master.dbo.spt_values x,

      master.dbo.spt_values u,

      master.dbo.sysprocesses s

   where l.rsc_type = v.number

   and   v.type = 'LR'

   and   l.req_status = x.number

   and   x.type = 'LS'

   and   l.req_mode + 1 = u.number

   and   u.type = 'L'

   and   req_spid = s.spid

   order by spID

END

DECLARE lock_cursor CURSOR

FOR SELECT dbid, ObjId, IndId FROM #locktable

  WHERE Type <>'DB' and Type <> 'FIL'



OPEN lock_cursor

FETCH NEXT FROM lock_cursor INTO @dbid, @ObjId, @IndId

WHILE @@FETCH_STATUS = 0

   BEGIN



   SELECT @string =

      'USE ' + db_name(@dbid) + char(13)

      + 'update #locktable set ObjName = name, ObjOwner = USER_NAME(uid)'

      + ' from sys.sysobjects where id = ' + convert(varchar(32),@objid)

      + ' and ObjId = ' + convert(varchar(32),@objid)

      + ' and dbid = ' + convert(varchar(32),@dbId)



   EXECUTE (@string)



   SELECT @string =

      'USE ' + db_name(@dbid) + char(13)

      + 'update #locktable set IndName = i.name from sys.sysindexes i '

      + ' where i.id = ' + convert(varchar(32),@objid)

      + ' and i.indid = ' + convert(varchar(32),@indid)

      + ' and ObjId = ' + convert(varchar(32),@objid)

      + ' and dbid = ' + convert(varchar(32),@dbId)

      + ' and #locktable.indid = ' + convert(varchar(32),@indid)



   EXECUTE (@string)



   FETCH NEXT FROM lock_cursor INTO @dbid, @ObjId, @IndId

   END

CLOSE lock_cursor

DEALLOCATE lock_cursor



SELECT * FROM #locktable

return (0)

-- END sp_lock2

GO

==================================================================

LIST ALL TABLES AND COLUMNS IN THE DATABASE



select sys.sysobjects.name as TableName, syscolumns.name as ColumnName,

syscolumns.colorder as FldOrder from sys.sysobjects inner join syscolumns on

syscolumns.id = sys.sysobjects.id where sys.sysobjects.type = 'U'

order by sys.sysobjects.name, syscolumns.colorder



==================================================================

CHANGE OBJECT OWNER



USE pubs

GO

EXEC sp_changeobjectowner 'authors', 'Mary'

GO



==================================================================

CHANGE DATABASE OWNER



USE pubs

GO

EXEC sp_changedbowner 'Bea'

GO



==================================================================

BCP NUMBER OF ROWS TRANSFERRED



CREATE TABLE #bcpROWCOUNT (line nvarchar(255))

INSERT INTO #bcpROWCOUNT (line)

EXEC master..xp_cmdshell 'bcp ...'

SELECT bcp_rows =  convert(int, substring(line, 1, charindex(' ', line)-1))

FROM #bcpROWCOUNT WHERE line like '% rows copied.'

DROP TABLE #bcpROWCOUNT





=================================================================

LIST LAST BACKUP FOR EACH DATABASE





SELECT DatabaseName=a.database_name, BackupDate=a.backup_date,

PhysicalDeviceName=physical_device_name, 

BackupSize=backup_size, 

Duration=duration 

FROM

(SELECT sd.name AS database_name, 

MAX(bs.backup_finish_date) AS backup_date

FROM master.dbo.sysdatabases sd 

LEFT OUTER JOIN msdb.dbo.backupset bs ON sd.name = bs.database_name 

LEFT OUTER JOIN --Must put in nested join 

( 

SELECT sd.name AS database_name, 

MAX(bs.backup_finish_date) AS backup_date, 

bm.physical_device_name, 

bs.backup_size/1024/1024 as backup_size, 

DATEDIFF(mi, bs.backup_start_date, bs.backup_finish_date) as duration 

FROM master.dbo.sysdatabases sd 

LEFT OUTER JOIN msdb.dbo.backupset bs ON sd.name = bs.database_name 

LEFT OUTER JOIN msdb.dbo.backupmediafamily bm ON bm.media_set_id = bs.media_set_id 

GROUP BY sd.name, bm.physical_device_name, bs.backup_size/1024/1024, 

DATEDIFF(mi, bs.backup_start_date, bs.backup_finish_date) 

) sq1 

ON sq1.database_name = sd.name 

AND sq1.backup_date = bs.backup_finish_date 

GROUP BY sd.name ) a, 

(SELECT sd.name AS database_name, 

MAX(bs.backup_finish_date) AS backup_date, 

sq1.physical_device_name, 

sq1.backup_size, 

sq1.duration 

FROM master.dbo.sysdatabases sd 

LEFT OUTER JOIN msdb.dbo.backupset bs ON sd.name = bs.database_name 

LEFT OUTER JOIN --Must put in nested join 

( 

SELECT sd.name AS database_name, 

MAX(bs.backup_finish_date) AS backup_date, 

bm.physical_device_name, 

bs.backup_size/1024/1024 as backup_size, 

DATEDIFF(mi, bs.backup_start_date, bs.backup_finish_date) as duration 

FROM master.dbo.sysdatabases sd 

LEFT OUTER JOIN msdb.dbo.backupset bs ON sd.name = bs.database_name 

LEFT OUTER JOIN msdb.dbo.backupmediafamily bm ON bm.media_set_id = bs.media_set_id 

GROUP BY sd.name, bm.physical_device_name, bs.backup_size/1024/1024, 

DATEDIFF(mi, bs.backup_start_date, bs.backup_finish_date) 

) sq1 

ON sq1.database_name = sd.name 

AND sq1.backup_date = bs.backup_finish_date 

GROUP BY sd.name, bs.backup_finish_date, sq1.physical_device_name, sq1.backup_size, sq1.duration 

 ) b

where a.database_name=b.database_name

and a.backup_date=b.Backup_date

ORDER BY DatabaseName

=================================================================

Generate Insert Statement for a Table.



EXEC DataAsInsCommand 'employee,titleauthor,pub_info'





IF OBJECT_ID('DataAsInsCommand') IS NOT NULL DROP PROC DataAsInsCommand

GO

SET QUOTED_IDENTIFIER OFF

GO

CREATE PROC DataAsInsCommand (

  @TableList varchar (200))

AS

SET NOCOUNT ON

DECLARE @position int, @exec_str varchar (2000), @TableName varchar (30)

DECLARE @name varchar(128), @xtype int, @status tinyint, @IsIdentity tinyint

SELECT @TableList = @TableList + ','

SELECT @IsIdentity = 0

SELECT @position = PATINDEX('%,%', @TableList)

WHILE (@position <> 0)

  BEGIN

    SELECT @TableName = SUBSTRING(@TableList, 1, @position - 1)

    SELECT @TableList = STUFF(@TableList, 1, PATINDEX('%,%', @TableList), '')

    SELECT @position = PATINDEX('%,%', @TableList)



    SELECT @exec_str = 'DECLARE fetch_cursor CURSOR FOR ' 

      + 'SELECT name, xtype, status FROM syscolumns WHERE id = object_id("' 

      + @TableName + '")'

    EXEC (@exec_str)



    OPEN fetch_cursor

    FETCH fetch_cursor INTO @name, @xtype, @status

    IF (@status & 0x80) <> 0 

      BEGIN

        SELECT @IsIdentity = 1

        SELECT 'SET IDENTITY_INSERT ' + @TableName + ' ON'

        SELECT 'GO'

      END

    SELECT @exec_str = "SELECT 'INSERT INTO " + @TableName + " VALUES (' + "



    --text or ntext

    IF (@xtype = 35) OR (@xtype = 99)

        SELECT @exec_str = @exec_str + '''"None yet"'''

    ELSE



    --image

    IF (@xtype = 34)

        SELECT @exec_str = @exec_str + '"' + '0xFFFFFFFF' + '"'

    ELSE



    --smalldatetime or datetime

    IF (@xtype = 58) OR (@xtype = 61)

        SELECT @exec_str = @exec_str + ' + ''"'' + ' + ' + CONVERT(varchar,' + @name + ',101)' + ' + ''"'''

    ELSE



    --varchar or char or nvarchar or nchar

    IF (@xtype = 167) OR (@xtype = 175) OR (@xtype = 231) OR (@xtype = 239)

        SELECT @exec_str = @exec_str + '''"'' + ' + @name + ' + ''"'''

    ELSE



    --uniqueidentifier

    IF (@xtype = 36)

        SELECT @exec_str = @exec_str + ' + ''"'' + ' + ' + CONVERT(varchar(255),' + @name + ')' + ' + ''"'''

    ELSE



    --binary or varbinary

    IF (@xtype = 173) OR (@xtype = 165)

        SELECT @exec_str = @exec_str + '"' + '0x0' + '"'

    ELSE



        SELECT @exec_str = @exec_str + 'ISNULL(CONVERT(varchar,' + @name + '), "null")'



    WHILE @@FETCH_STATUS <> -1 

      BEGIN

        FETCH fetch_cursor INTO @name, @xtype, @status

        IF (@@FETCH_STATUS = -1) BREAK

        IF (@status & 0x80) <> 0 

          BEGIN

            SELECT @IsIdentity = 1

            SELECT 'SET IDENTITY_INSERT ' + @TableName + ' ON'

            SELECT 'GO'

          END



        --text or ntext

        IF (@xtype = 35) OR (@xtype = 99)

           SELECT @exec_str = @exec_str + ' + '',''' + ' + ''"None yet"'''

        ELSE



        --image

        IF (@xtype = 34)

           SELECT @exec_str = @exec_str + ' + "," + ' + '"' + '0xFFFFFFFF' + '"'

        ELSE



        --smalldatetime or datetime

        IF (@xtype = 58) OR (@xtype = 61)

           SELECT @exec_str = @exec_str + ' + ","' + ' + ''"'' + ' + ' + CONVERT(varchar,' + @name + ',101)' + ' + ''"'''

        ELSE



        --varchar or char or nvarchar or nchar

        IF (@xtype = 167) OR (@xtype = 175) OR (@xtype = 231) OR (@xtype = 239)

           SELECT @exec_str = @exec_str + ' + '',''' + ' + ''"'' + ' + @name + ' + ''"'''

        ELSE



        --uniqueidentifier

        IF (@xtype = 36)

           SELECT @exec_str = @exec_str + ' + ","' + ' + ''"'' + ' + ' + CONVERT(varchar(255),' + @name + ')' + ' + ''"'''

        ELSE



        --binary or varbinary

        IF (@xtype = 173) OR (@xtype = 165)

           SELECT @exec_str = @exec_str + ' + "," + ' + '"' + '0x0' + '"'

        ELSE



           SELECT @exec_str = @exec_str + ' + ","' + ' + ISNULL(CONVERT(varchar,' + @name + '), "null")'

      END 



    CLOSE fetch_cursor

    DEALLOCATE fetch_cursor



    SELECT @exec_str = @exec_str + '+ ")" FROM ' + @TableName 

    SELECT @exec_str

    EXEC(@exec_str)

    SELECT 'GO'



    IF @IsIdentity = 1

       BEGIN

         SELECT @IsIdentity = 0

         SELECT 'SET IDENTITY_INSERT ' + @TableName + ' OFF'

         SELECT 'GO'

       END

  END

GO



=====================================================================

Export to Excel



EXEC ExportToExcel @server = '.',

                   @uname = 'sa',

                   @QueryText = 'SELECT au_fname FROM pubs..authors',

                   @filename = 'c:\ImportToExcel.xls'





IF OBJECT_ID('ExportToExcel') IS NOT NULL DROP PROC ExportToExcel

GO



CREATE PROCEDURE ExportToExcel (

  @server sysname = null,

  @uname sysname = null,

  @pwd sysname = null,

  @QueryText varchar(200) = null,

  @filename varchar(200) = 'c:\ImportToExcel.xls'

)

AS

DECLARE @SQLServer int,

        @QueryResults int,

        @CurrentResultSet int,

        @object int,

        @WorkBooks int,

        @WorkBook int,

        @Range int,

        @hr int,

        @Columns int,

        @Rows int,

        @indColumn int,

        @indRow int,

        @off_Column int,

        @off_Row int,

        @code_str varchar(100),

        @result_str varchar(255)



IF @QueryText IS NULL 

  BEGIN

    PRINT 'Set the query string'

    RETURN

  END



-- Sets the server to the local server

IF @server IS NULL SELECT @server = @@servername



-- Sets the username to the current user name

IF @uname IS NULL SELECT @uname = SYSTEM_USER



SET NOCOUNT ON



EXEC @hr = sp_OACreate 'SQLDMO.SQLServer', @SQLServer OUT

IF @hr <> 0

BEGIN

    PRINT 'error create SQLDMO.SQLServer'

    RETURN

END



--  Connect to the SQL Server

IF @pwd IS NULL

  BEGIN

    EXEC @hr = sp_OAMethod @SQLServer, 'Connect', null, @server, @uname

    IF @hr <> 0

       BEGIN

         PRINT 'error Connect'

         RETURN

       END

  END

ELSE

  BEGIN

    EXEC @hr = sp_OAMethod @SQLServer, 'Connect', null, @server, @uname, @pwd

    IF @hr <> 0

      BEGIN

        PRINT 'error Connect'

        RETURN

      END

  END



SELECT @result_str = 'ExecuteWithResults("' + @QueryText + '")'

EXEC @hr = sp_OAMethod @SQLServer, @result_str, @QueryResults OUT

IF @hr <> 0

BEGIN

    PRINT 'error with method ExecuteWithResults'

    RETURN

END



EXEC @hr = sp_OAMethod @QueryResults, 'CurrentResultSet', @CurrentResultSet OUT

IF @hr <> 0

BEGIN

    PRINT 'error get CurrentResultSet'

    RETURN

END



EXEC @hr = sp_OAMethod @QueryResults, 'Columns', @Columns OUT

IF @hr <> 0

BEGIN

    PRINT 'error get Columns'

    RETURN

END



EXEC @hr = sp_OAMethod @QueryResults, 'Rows', @Rows OUT

IF @hr <> 0

BEGIN

    PRINT 'error get Rows'

    RETURN

END



EXEC @hr = sp_OACreate 'Excel.Application', @object OUT

IF @hr <> 0

BEGIN

    PRINT 'error create Excel.Application'

    RETURN

END



EXEC @hr = sp_OAGetProperty @object, 'WorkBooks', @WorkBooks OUT

IF @hr <> 0

BEGIN

    PRINT 'error create WorkBooks'

    RETURN

END



EXEC @hr = sp_OAGetProperty @WorkBooks, 'Add', @WorkBook OUT

IF @hr <> 0

BEGIN

    PRINT 'error with method Add'

    RETURN

END



EXEC @hr = sp_OAGetProperty @object, 'Range("A1")', @Range OUT

IF @hr <> 0

BEGIN

    PRINT 'error create Range'

    RETURN

END



SELECT @indRow = 1

SELECT @off_Row = 0

SELECT @off_Column = 1



WHILE (@indRow <= @Rows)

BEGIN

SELECT @indColumn = 1



WHILE (@indColumn <= @Columns)

BEGIN



EXEC @hr = sp_OAMethod @QueryResults, 'GetColumnString', @result_str OUT, @indRow, @indColumn

IF @hr <> 0

BEGIN

    PRINT 'error get GetColumnString'

    RETURN

END



EXEC @hr = sp_OASetProperty @Range, 'Value', @result_str

IF @hr <> 0

BEGIN

    PRINT 'error set Value'

    RETURN

END



EXEC @hr = sp_OAGetProperty @Range, 'Offset', @Range OUT, @off_Row, @off_Column

IF @hr <> 0

BEGIN

    PRINT 'error get Offset'

    RETURN

END



SELECT @indColumn = @indColumn + 1



END



SELECT @indRow = @indRow + 1

SELECT @code_str = 'Range("A' + LTRIM(str(@indRow)) + '")'

EXEC @hr = sp_OAGetProperty @object, @code_str, @Range OUT

IF @hr <> 0

BEGIN

    PRINT 'error create Range'

    RETURN

END



END



SELECT @result_str = 'exec master..xp_cmdshell ''del ' + @filename + ''', no_output'

EXEC(@result_str)

SELECT @result_str = 'SaveAs("' + @filename + '")'

EXEC @hr = sp_OAMethod @WorkBook, @result_str

IF @hr <> 0

BEGIN

    PRINT 'error with method SaveAs'

    RETURN

END



EXEC @hr = sp_OAMethod @WorkBook, 'Close'

IF @hr <> 0

BEGIN

    PRINT 'error with method Close'

    RETURN

END



EXEC @hr = sp_OADestroy @object

IF @hr <> 0

BEGIN

    PRINT 'error destroy Excel.Application'

    RETURN

END



EXEC @hr = sp_OADestroy @SQLServer

IF @hr <> 0

BEGIN

    PRINT 'error destroy SQLDMO.SQLServer'

    RETURN

END

GO

==================================================================

KILLING ALL USER SESSIONS IN A DATABASE



CREATE PROC uspKillUsers

  @p_DBName sysname = NULL

AS

/* Must be run from master             */

USE master

/* Check Paramaters                    */

/* Check for a DB name                 */

IF (@p_DBName IS NULL)

BEGIN

  PRINT 'You must supply a DB Name'

  RETURN

END -- DB is NULL

IF (@p_DBName = 'master')

BEGIN

  PRINT 'Only application databases!'

  RETURN

END -- Master supplied



SET NOCOUNT ON



/* Declare Variables                   */

DECLARE @vspid INT,

        @vSQL  NVARCHAR(255)



/* Declare the Table Cursor (Identity) */

DECLARE c_Users CURSOR

   FAST_FORWARD FOR

 SELECT spid

   FROM master..sysprocesses (NOLOCK)

  WHERE db_name(dbid) = @p_DBName



OPEN c_Users



FETCH NEXT FROM c_Users INTO @vspid

WHILE (@@fetch_status <> -1)

BEGIN

  IF (@@fetch_status <> -2)

  BEGIN

    SELECT @vSQL = 'KILL ' + convert(NVARCHAR, @vspid)

--    PRINT @vSQL

    EXEC (@vSQL)

  END -- -2

  FETCH NEXT FROM c_Users INTO @vspid

END -- While



CLOSE c_Users

DEALLOCATE c_Users





==================================================================

SHOW STATISTICS



Declare @name char(150)

Declare @index char(150)

Declare @id int

declare a cursor for 

SELECT name,id FROM sys.sysobjects WHERE (xtype = 'U')

 

open a

fetch next from a into @name,@id

while (@@fetch_status=0)

begin

    declare b cursor for 

SELECT name FROM sys.sysindexes WHERE id=@id and status!=8388704 and status!=10485856

    open b

    fetch next from b into @index

    while (@@fetch_status=0)

    begin

          print @name + " " + @index

         DBCC SHOW_STATISTICS (@name,@index )

         fetch next from b into @index

    end

    close b

    deallocate b

    fetch next from a into @name,@id

end

close a

deallocate a

==================================================================

DISABLE ALL JOBS STORED PROCEDURE SQL SERVER AGENT



CREATE PROC DisableSQLServerAgentJobs 



AS 



SET NOCOUNT ON 



CREATE TABLE #JobNames 

( 

JobName SYSNAME NOT NULL 

) 



INSERT INTO #JobNames 

SELECT name 

FROM msdb.dbo.sysjobs 

ORDER BY name 



DECLARE @jobname SYSNAME 

DECLARE @jobid UNIQUEIDENTIFIER 



DECLARE disablejobs CURSOR FOR 

SELECT JobName 

FROM #JobNames 



SET @jobid = NULL 



OPEN disablejobs 

FETCH NEXT FROM disablejobs INTO @jobname 



WHILE @@FETCHSTATUS = 0 

BEGIN 





EXEC msdb.dbo.sp_verifyjobidentifiers '@jobname', '@jobid', @jobname OUTPUT, @jobid OUTPUT 



EXEC msdb.dbo.sp_updatejob @jobid, @enabled = 0 



SET @jobid = NULL 



FETCH NEXT FROM disablejobs INTO @jobname 



END 



CLOSE disablejobs 

DEALLOCATE disablejobs 



DROP TABLE #JobNames 



RETURN 



==================================================================

SHRINK HUGE TRANSACTION LOG FILE



Put the database in single user mode



EXEC sp_dboption 'single user' 'true'



EXEC sp_detach_db @dbname = <your database name>



---Change the name of the log file..example MyDatabase_log_old.ldf



EXEC sp_attach_single_file_db @dbname = <your database name>,

   @physname = 'path to your database .mdf' ---example

'd:\SQL\Data\MyDatabase_data.mdf'





EXEC sp_dboption 'single user' 'false'



This will create a new log file of 504kb 

==================================================================

SCRIPT OUT ALL OBJECTS from Database



use master

go

declare @command varchar(2000)

set @command = 'master.dbo.xp_cmdshell '+'c:\Program Files\Microsoft SQL Server\MSSQL\Upgrade\'+'scptxfr.exe ' +            ' /s ServerName /I /d Database /f ' + 'c:\temp\Database.sql'

select @commandexec @command







==================================================================

WRITE TO TXT FILE USING XP_CMDSHELL



CREATE   PROC WriteToTextFile

@msg VARCHAR(7999),

@file VARCHAR(100),

@overwrite BIT = 0

AS



/*

   Date written: January 12th 2001

  Purpose: To log messages to text files from stored 

procedures/triggers/sql scripts

  Input parameters: message, file name, overwrite flag (1 to overwrite, 0 

to append to file, 0 is the default)

  Example: EXEC WriteToTextFile 'Duplicates found','C:\logfile.txt',0

  Tested on: SQL Server Version 7.0, 2000, 2005

  Remarks: You should have permissions required through access file system 

through xp_cmdshell

           See SQL Server Books Online for xp_cmdshell if you are having 

problems with this procedure





*/



BEGIN

SET NOCOUNT ON

DECLARE @execstr VARCHAR(255)

SET @execstr = RTRIM('echo ' + COALESCE(LTRIM(@msg),'-') + CASE WHEN 

(@overwrite = 1) THEN ' > ' ELSE ' >> ' END + RTRIM(@file))

EXEC master..xp_cmdshell @execstr

SET NOCOUNT OFF

END





==================================================================

EXEC ExportToWord @Text = 'Test example',

                  @filename = 'c:\ImportToWord.doc'





IF OBJECT_ID('ExportToWord') IS NOT NULL DROP PROC ExportToWord

GO



CREATE PROCEDURE ExportToWord (

  @Text varchar(200) = null,

  @filename varchar(200) = 'c:\ImportToWord.doc'

)

AS

DECLARE @object int,

        @Range int,

        @Documents int,

        @Document int,

        @hr int,

        @result_str varchar(255)



IF @Text IS NULL 

  BEGIN

    PRINT 'You should write text'

    RETURN

  END



SET NOCOUNT ON



EXEC @hr = sp_OACreate 'Word.Application', @object OUT

IF @hr <> 0

BEGIN

    PRINT 'error create Word.Application'

    RETURN

END



EXEC @hr = sp_OAGetProperty @object, 'Documents', @Documents OUT

IF @hr <> 0

BEGIN

    PRINT 'error create Documents'

    RETURN

END



EXEC @hr = sp_OAMethod @Documents, 'Add', @Document OUT

IF @hr <> 0

BEGIN

    PRINT 'error with method Add'

    RETURN

END



EXEC @hr = sp_OAGetProperty @Document, 'Range', @Range OUT

IF @hr <> 0

BEGIN

    PRINT 'error create Range'

    RETURN

END



EXEC @hr = sp_OASetProperty @Range, 'Text', @Text

IF @hr <> 0

BEGIN

    PRINT 'error set Text'

    RETURN

END



SELECT @result_str = 'SaveAs("' + @filename + '")'

EXEC @hr = sp_OAMethod @Document, @result_str

IF @hr <> 0

BEGIN

    PRINT 'error with method SaveAs'

    RETURN

END



EXEC @hr = sp_OAMethod @Documents, 'Close'

IF @hr <> 0

BEGIN

    PRINT 'error with method Close'

    RETURN

END



EXEC @hr = sp_OADestroy @object

IF @hr <> 0

BEGIN

    PRINT 'error destroy Word.Application'

    RETURN

END

GO

==================================================

FIND USER DEFINED STORED PROCEDURES



select routine_name as 'Stored Procedure'

from INFORMATION_SCHEMA.ROUTINES

where routine_type='procedure'

and objectproperty(object_id(routine_name),'IsMsShipped')=0



===================================================

SP_SPACEUSED for every table



if exists (select * from sys.sysobjects where id = object_id(N'[dbo].[SpacedUsedinDB]') and OBJECTPROPERTY(id, N'IsProcedure') = 1)

drop procedure [dbo].[SpacedUsedinDB]

GO



Create procedure SpacedUsedinDB

@SourceDB	varchar(128)

as

/*

exec SpacedUsedinDB 'mydb'

*/



set nocount on



declare @sql varchar(128)

	create table #tables(name varchar(128))

	

	select @sql = 'insert #tables select TABLE_NAME from ' + @SourceDB + '.INFORMATION_SCHEMA.TABLES where TABLE_TYPE = ''BASE TABLE'''

	exec (@sql)

	

	create table #SpaceUsed (name varchar(128), rows varchar(11), reserved varchar(18), data varchar(18), index_size varchar(18), unused varchar(18))

	declare @name varchar(128)

	select @name = ''

	while exists (select * from #tables where name > @name)

	begin

		select @name = min(name) from #tables where name > @name

		select @sql = 'exec ' + @SourceDB + '..sp_executesql N''insert #SpaceUsed exec sp_spaceused ' + @name + ''''

		exec (@sql)

	end

	select * from #SpaceUsed

	drop table #tables

	drop table #SpaceUsed

go





===================================================

TABLE SPACE USAGE SCRIPT

DBCC UpdateUsage (0)WITH  COUNT_ROWS, NO_INFOMSGS



===================================================





-- We will create a table to store the information:





	CREATE Table #SpaceUsedByObject

	( 	

	ObjName sysname,

	TotalSpaceUsed INT,

	DataSpaceUsed INT,

	IndexSpaceUsed INT,

	RowCnt INT,

	TodayDate DateTime Default Getdate()

	)







INSERT INTO #SpaceUsedByObject(ObjName,TotalSpaceUsed)

  SELECT Object_Name(sys.sysindexes.ID),SUM(Used)

   FROM sys.sysindexes JOIN sys.sysobjects

	   ON sys.sysindexes.Id=sys.sysobjects.Id and type='u'

   WHERE Indid IN (0,1,255)

   GROUP BY sys.sysindexes.ID



-- We will create a temporary table (a table variable could also be used):

CREATE Table #DataSpace 

(

ObjName sysname,

DataSpaceUsed INT,

rowcnt INT

)





INSERT INTO #DataSpace

 SELECT Object_Name(sys.sysindexes.ID),Dpages,rowcnt

  FROM sys.sysindexes 

       JOIN sys.sysobjects 

	 ON sys.sysindexes.Id=sys.sysobjects.Id 

	 and type='u'

  WHERE Indid IN (0, 1)



-- Now we will add the Text and images pages to Dpages:



UPDATE #DataSpace

SET DataSpaceUsed= DataSpaceUsed 

	+ (SELECT ISNULL(SUM(Used),0)

		FROM sys.sysindexes S1

		WHERE Object_Name(s1.Id)= #DataSpace.ObjName	

		AND indid=255

	   )	







UPDATE #SpaceUsedByObject

SET IndexSpaceUsed = TotalSpaceUsed

         	- (SELECT DataSpaceUsed

           	    FROM #DataSpace S1

                WHERE S1.ObjName=#SpaceUsedByObject.ObjName

                AND #SpaceUsedByObject.IndexSpaceUsed IS NULL

	           )

 WHERE IndexSpaceUsed IS NULL	



-- Now Data pages and row count:

UPDATE #SpaceUsedByObject

SET DataSpaceUsed = ( SELECT S1.DataSpaceUsed

                       FROM #DataSpace S1

                       WHERE S1.ObjName=#SpaceUsedByObject.ObjName

	                 ),

   rowcnt=( SELECT S1.rowcnt

	          FROM #DataSpace S1

             WHERE S1.ObjName=#SpaceUsedByObject.ObjName

          )

 WHERE DataSpaceUsed IS NULL



SELECT * FROM  #SpaceUsedByObject ORDER BY  TotalSpaceUsed DESC

===================================================

SQL PROFILER TO CHECK STORED PROC RECOMPILATION



Use SQL Server Profiler to determine which stored procedures has been recompiled too often.

To check the stored procedure has been recompiled, run SQL Server Profiler and choose to trace the event in the "Stored Procedures" category called "SP:Recompile". You can also trace the event "SP:StmtStarting" to see at what point in the procedure it is being recompiled. When you identify these stored procedures, you can take some correction actions to reduce or eliminate the excessive recompilations.



=============================================================

Get a LIST OF INDEXES in a Database





select o.name as 'Table', i.name as 'Index', 

   case indid

when 0 then 'Primary Key'

when 1 then 'Clustered'

else 'Non-clustered'

   end as 'IndexType'

from sys.sysindexes i

join sys.sysobjects o on o.id = i.id

order by 1,indid,2



===================================================================

VBscript to delete a file



 '**********************************************************************

   '  Visual Basic ActiveX Script

   '************************************************************************

   Function Main()

      Dim fso

      Set fso = CreateObject("Scripting.FileSystemObject")

      fso.DeleteFile('C:\yourpath\yourfile.txt')



      set fso = NOTHING

   End Function

==================================================

FIND KEYWORD IN STORED PROCS, TRIGGERS FUNCTIONS



CREATE procedure FindKeyWord 

(@object varchar(255)) 

as 



SELECT distinct 

'type' = case type 

when 'FN' then 'Scalar function' 

when 'IF' then 'Inlined table-function' 

when 'P' then 'Stored procedure' 

when 'TF' then 'Table function' 

when 'TR' then 'Trigger' 

when 'V' then 'View' 

end, 

o.[name], 

KeyWord = @object 

FROM dbo.sysobjects o (NOLOCK) 

JOIN dbo.syscomments c (NOLOCK) 

ON o.id = c.id 

where c.text like '%'+@object+'%' 

go 



findkeyword 'contact'

==================================================

TIMEOUT SETTING FOR ANALYSIS SERVICES



In the Server Properties dialog box in Analysis Manager, under the Processing tab, one can set a Server Timeout property that in turn sets both DSO Server.Timeout and HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\OLAP

Server\CurrentVersion\MaxOLEDBTimeout to the same value. 



Default timeout is 3600(seconds). 



==================================================

CHANGE DATABASE OBJECT OWNER FOR LOTS OF OBJECTS

UNDOCUMENTED SP COMMAND



Run the following query in Query Analyzer (with the "Results in Text" option, not with the "Results in Grid" option):

 

SELECT 'EXEC sp_changeobjectowner '''+QUOTENAME(user_name(uid))+'.'+QUOTENAME(name)+''', ''NewObjectOwner'''

FROM sys.sysobjects WHERE type='U' and objectproperty(id,'IsMsShipped')=0 and uid<>USER_ID('NewObjectOwner') ORDER BY uid,name

 

Then copy the code from the result pane into the query pane and execute it. Before that change NewObjectOwner with the name of the desired new owner.

 

An easier way (to avoid the copy/paste operation) is to use an undocumented procedure, like this:

 

EXEC sp_execresultset 'SELECT ''EXEC sp_changeobjectowner ''''''+QUOTENAME(user_name(uid))+''.''+QUOTENAME(name)+'''''', ''''NewObjectOwner''''''

FROM sys.sysobjects WHERE type=''U'' and objectproperty(id,''IsMsShipped'')=0 and uid<>USER_ID(''NewObjectOwner'') ORDER BY uid,name'

 

Again, make sure that you changed NewObjectOwner with the name of the desired new owner.



==================================================

SINGLE ATTACH of a detached DB



If your database has only one data file, you can try 

sp_attach_single_file_db. For example:

---

EXEC sp_attach_single_file_db @dbname = 'NorthWind', 

   @physname = 'c:\Program Files\Microsoft SQL Server\MSSQL\Data\NorthWind.mdf'



==================================================

MIGRATING FROM FOXPRO TO SQL Server 2005



To migrate from FOX to SQL using DTS, follow these steps:



1> Create a DSN

        a) Select "Driver para o Microsoft Visual Foxpro"option.

        b) Select Free Table Directory Radio Button

        c) Specify a DSN name

        d) Click on browse button and select the directory where all Foxpro files (.DBF) are residing.

        e) Click OK

2> Go to SQL Server Enterprise manager

        a) Select "Database" option

        b) If u want to create a new database, go to the right pane and right click and select import option. This will start DTS for you.

        c) Click next and select source as "Driver para o Microsoft Visual Foxpro".

        d) From the drop down (user/system DSN) select the DSN you created in step 1.

        e) Click on next and select the destination SQL database. If you want to create a new one, select <new> from the drop down, or else select any existing database.

        f) Click next and select "Copy table(s) and  view(s) from the source database" radio button

        g) Click next and it will display you the list of all DBF files in the directory specified in the DSN,. Either select all and check only those files which u would like to copy. Destination file names will appear automatically. If you want to change the ownership of the SQL table change it right here (default owner is dbo).

        h) SELECT TRANSFORM OPTION (3rd CLOUMN) AND CHANGE ALL "DATE" FIELDS OF FOXPRO TO "DATETIME" FIELDS. BY-DEFAULT THEY WILL BE "SMALLDATETIME" TYPE. 

        i) Select whether you want the fields to be NULL or not. (My recommendation is u select NULL, except for the PK)

        j) Check "Run immediately" check box.

        k) ALSO CHECK THE  "SAVE DTS PACKAGE" CHECK BOX. SELECT "SQL SERVER" RADIO BUTTON.

        l) Click next, give some meaningful name to the DTS package with description. Also specify the server name where the package will be deployed, along with the authentication details.

        m) Click on next and then click on finish.







==================================================

EXECUTING BIG BATCH BY PIECEMEAL

SET ROWCOUNT 1000



WHILE 1 = 1

BEGIN

	UPDATE Basket

	SET Inactive = 1

	WHERE ItemAddedDate < DATEADD(dd, -30, CURRENT_TIMESTAMP) AND Inactive = 0



	IF @@ROWCOUNT = 0 

	BEGIN

		BREAK

	END

	ELSE

	BEGIN

		/* CHECKPOINT will work for databases in simple recovery mode.

		Replace it with a BACKUP LOG command, if your database is in full recovery mode */

		CHECKPOINT 

	END

END

=====================================================

RENAME a FILE in a Windows folder with TIMESTAMP



The datestring can be formattted from getdate()



DECLARE @cmd sysname, @var1 sysname, @var2 sysname

SET @var2 = '10222004'

SET @var = 'ren C:\backupfilename.bak backupfilename'

SET @cmd = @var + @var2 + '.bak'

EXEC master..xp_cmdshell @cmd

===============================================

DBCC REBUILD LOG



use master

go

dbcc rebuild_log ('database_name', 'logfile_path_name')

--- 



===============================================



CREATE DATABASE





CREATE DATABASE Testdb ON PRIMARY (

    NAME = TestdbSystem

  , FILENAME = 'C:\Program Files\Microsoft SQL Server\MSSQL\Data\TestdbSystem01.mdf'

  , SIZE = 5MB

  , MAXSIZE = 10MB

  , FILEGROWTH = 1MB

)

LOG ON (

    NAME = TestdbLog

  , FILENAME = 'C:\Program Files\Microsoft SQL Server\MSSQL\Data\TestdbSystem01.ldf'

  , SIZE = 1MB

  , MAXSIZE = 5MB

  , FILEGROWTH = 1MB

)

=========================================================

CHARINDEX TO PARSE DATA IN A COLUMN  - EXAMPLE: JANE SMITH



SELECT fname = SUBSTRING(empname, 1, charindex(' ', empname) - 1),

       lname = SUBSTRING(empname, charindex(' ', empname) + 1, 8000)

FROM   tablename



========================================================

CREATE FILEGROUP





ALTER DATABASE Testdb

  ADD FILEGROUP UserDataGroup

=======================================================

RENAME DATABASE



EXEC sp_renamedb 'old_name', 'new_name'

========================================================

Generate INSERT statement





To generate INSERT statements for table 'titles':



EXEC sp_generate_inserts 'titles'



===========================================================

LOCATE LARGEST TABLES in your database



USE master

GO



IF EXISTS (SELECT 1 FROM sys.sysobjects WHERE name = 'sp_show_large_tables' AND type = 'P')

DROP PROC sp_show_large_tables

GO



CREATE PROC sp_show_large_tables

(

@HowMany			int	= NULL



AS



BEGIN

declare @IncludeSystemTableOrNot 	bit

set @IncludeSystemTableOrNot=0

	IF @HowMany > 0

	SET ROWCOUNT @HowMany



	SELECT [Table Name], (SELECT rows FROM sys.sysindexes s WHERE s.indid < 2 AND s.id = OBJECT_ID(a.[Table Name])) AS [Row count], [Total space used (MB)] FROM  

	(

	SELECT	QUOTENAME(USER_NAME(o.uid)) + '.' + QUOTENAME(OBJECT_NAME(i.id)) AS [Table Name],

		CONVERT(numeric(15,2),(((CONVERT(numeric(15,2),SUM(i.reserved)) * (SELECT low FROM master.dbo.spt_values (NOLOCK) WHERE number = 1 AND type = 'E')) / 1024.)/1024.)) AS [Total space used (MB)]

	FROM	sys.sysindexes i (NOLOCK)

			INNER JOIN 

		sys.sysobjects o (NOLOCK) 

			ON 

		i.id = o.id AND 

		((@IncludeSystemTableOrNot = 1 AND o.type IN ('U', 'S')) OR o.type = 'U') AND 

		((@IncludeSystemTableOrNot = 1)OR (OBJECTPROPERTY(i.id, 'IsMSShipped') = 0))

	WHERE	indid IN (0, 1, 255)

	GROUP BY	QUOTENAME(USER_NAME(o.uid)) + '.' + QUOTENAME(OBJECT_NAME(i.id))

	

	) as a

ORDER BY	[Total space used (MB)] DESC





	SET ROWCOUNT 0

END



GO

==================================================================

RESET THE SA (sa) PASSWORD



1. Login to the SQL Server box as the Administrator.

2. Run SQL Server Enterprise Manager.

3. Right-click the server name and choose 'Edit SQL Server Registration properties'.

4. Choose 'Use Windows authentication' and click OK button.

5. Expand a server, expand a Security and click Logins.

6. Double-click the sa login and specify new password on the General tab.





=========================================================================

bcp example



bcp "exec TIC.dbo.XMLpartExport 

'XLSImport_PartsBOM_CD3SN','XLSImport_EngrsBOM_CD3SN'" QUERYOUT "C:\psplm 

NEW\TIC\FileExists\XML\XLSImport_PartsBOM_CD3SN.TMP" -U "sa" -P "mypwd" -S 

Lama14\PS -c -r -t

===================================================

INDEX FRAGMENTATION, MAINTENANCE



USE pubs

DBCC SHOWCONTIG WITH TABLERESULTS, ALL_INDEXES

================================================

GRANT DATABASE RESTORE RIGHT



Example of using the sp_addsrvrolemember stored procedure to add John to the dbcreator fixed server role:



EXEC sp_addsrvrolemember 'Mary', 'dbcreator'





======================================================

 FIND DUPLICATES IN A TABLE



SELECT columnname, count(*)

FROM TABLEX

GROUP BY columnname

HAVING count(*) > 1







=====================================================



======================================================================

DDL Trigger Example



USE master;

GO

SET NOCOUNT ON

SET QUOTEDIDENTIFIER ON



IF EXISTS (SELECT name FROM sys.triggers

       WHERE parentclass = 0 AND 

       name = 'trMasterDBFilter')

BEGIN

  PRINT 'DDL Trigger "trMasterDBFilter" 

     already exists in ' 

  + DBNAME() + ' database. Dropping and recreating it.';

  

  DROP TRIGGER trMasterDBFilter

  ON DATABASE;

END;

GO 



CREATE TRIGGER trMasterDBFilter

ON DATABASE

FOR DDLTABLEVIEWEVENTS, 

  DDLSYNONYMEVENTS,

  DDLFUNCTIONEVENTS,

  DDLPROCEDUREEVENTS,

  DDLEVENTNOTIFICATIONEVENTS,

  DDLASSEMBLYEVENTS,

  DDLTYPEEVENTS,

  DDLXMLSCHEMACOLLECTIONEVENTS,

  DDLPARTITIONEVENTS

AS

BEGIN

   SET NOCOUNT ON;



   ROLLBACK;



   PRINT 'Certain DDL Statements are not allowed in ' + 

      DBNAME()  + ' database. Run  ';

   PRINT 'DISABLE TRIGGER trMasterDBFilter 

       ON DATABASE';

   PRINT 'if you really want to execute those DDL statements.';

   

   DECLARE @xmlEventData XML;

   DECLARE @textData nvarchar(max);

   SELECT @xmlEventData = EVENTDATA();



   PRINT ''

   SET @textData = @xmlEventData.value

   ('(/EVENTINSTANCE/TSQLCommand/CommandText)[1]', 

    'nvarchar(max)');

   PRINT 'DDL Statement: ' + @textData

     

   SET @textData = @xmlEventData.value

   ('(/EVENTINSTANCE/LoginName)[1]', 

    'nvarchar(max)');

   PRINT 'Executed by: ' + @textData

   PRINT ''

END;

GO





======================================================================

SQL Server 2005 Performance Tips and Hints





The following is a list of tips that can help you improve your SQL Server 2005 performance:



Refrain from using user defined functions (UDF) in a select statement that may potentially return many records. UDFs are executed as many times as there are rows in a returned result. A query that returns 10,000,000 rows calls the UDF 10,000,000 times. Transact-SQL is an interpreted language. 10 millon call is a lot.



Create SQL statements that utilize defined table indexes. Using indexes minimizes the amount of table scan which in most cases will be much slower than an index scan. 

The single best performance increase on a SQL Server computer comes from spreading I/O among multiple drives. Adding memory is a close second. Having many smaller drives is better than having one large drive for SQL Server machines. Even though the seek time is faster in larger drives, you will still get a tremendous performance improvement by spreading files, tables, and logs among more than one drive. 



Monitoring a computer using any performance monitor can slightly impact the performance of the server. It's recommended to run performance monitors remotely (if the monitor supports this feature) to reduce the effect on the computer being monitored. The monitor output should go to the monitoring server in order to decreas the load on the server being monitored.



======================================================================

FIND TABLE SPACE USAGE IN ENTIRE DATABASE



create table TableSpaceUsed( 



name varchar(50), 



rows int, 



reserved varchar (50), 



data varchar (50), 



IndexSize varchar(50), 



unused varchar(50) 



) 







INSERT TableSpaceUsed EXEC sp_MSForeachtable @command1 = "print '?'", @command2 = " sp_spaceused '?'" 







SELECT name, rows, data, IndexSize from TableSpaceUsed 



WHERE NAME <> 'TableSpaceUsed' 







DROP TABLE TableSpaceUsed 



======================================================================

EMAIL - Batch Script for Windows SMTP SQL DTS or SSIS or anything else 

======================================================================



Set objEmail = CreateObject("CDO.Message")



objEmail.From = "robert.knight@gmacrfc.com"

objEmail.To = "Lee.Mcbride@gmacrfc.nl;robert.knight@gmacrfc.com"

objEmail.cc = "Cecilia.Laube@gmacrfc.nl;Steven.Soet@gmacrfc.nl;Catia.Cunha@gmacrfc.nl;Jaco.Rooze@gmacrfc.nl;Erik.Roelofs@gmacrfc.de;Dave.Miller@gmacrfc.de;Victor.Kleyweg@gmacrfc.nl;Jan.Broekhof@gmacrfc.nl;Jari.Jison@gmacrfc.com;Norbert.Lind@gmacrfc.de;Lies.van.Lieshout@gmacrfc.nl"



objEmail.Subject = "Atlas Daily Data Load" 



objEmail.Textbody = "The Atlas Daily Data has now sucessfully processed into the Data Warehouse" & _

vbnewline & vbnewline & "The Data is now ready for you to use" & _ 

vbnewline & vbnewline & "Kindest Regards" & _

vbnewline & vbnewline & "DataWarehouse Team CE-operations"

objEmail.Configuration.Fields.Item _

    ("http://schemas.microsoft.com/cdo/configuration/sendusing") = 2

objEmail.Configuration.Fields.Item _

    ("http://schemas.microsoft.com/cdo/configuration/smtpserver") = _

        "172.20.127.22" 

objEmail.Configuration.Fields.Item _

    ("http://schemas.microsoft.com/cdo/configuration/smtpserverport") = 25

objEmail.Configuration.Fields.Update



objEmail.Send



======================================================================



/**************************************************************************************

*

*  Find the largest Tables in the Database

*  Robert Knight GMAC RFC

*  robert.knight@gmacrfc.com

*  v1-

*

**************************************************************************************/





======================================================================



DECLARE @id		INT			

DECLARE @type		CHARACTER(2) 		

DECLARE	@pages		INT			

DECLARE @dbname 	SYSNAME

DECLARE @dbsize 	dec(15,0)

DECLARE @bytesperpage	dec(15,0)

DECLARE @pagesperMB	dec(15,0)



-- Create a temp table to populate the data

CREATE TABLE #tbl_sizes

(

	objid		int null,

	rows		int null,

	reserved	dec(15) null,

	data		dec(15) null,

	indexp		dec(15) null,

	unused		dec(15) null

)



SET NOCOUNT ON



-- Create the  cursor to loop through the user tables in the database ***Faster Using SET NOCOUNT ON****



DECLARE c_tables CURSOR FOR

SELECT  ID 	

FROM 	sysobjects

WHERE	xtype = 'U'





OPEN c_tables



FETCH NEXT FROM c_tables

INTO  @id



WHILE @@fetch_status = 0

BEGIN



	/* Code from system stored procedures sp_spaceused */

INSERT INTO	 #tbl_sizes (objid, reserved)

SELECT objid = @id, sum(reserved)

	FROM sysindexes

		WHERE indid in (0, 1, 255)

				and id = @id



SELECT @pages = sum(dpages)

	FROM sysindexes

		WHERE indid < 2

			and id = @id

	

SELECT @pages = @pages + isnull(sum(used), 0)

		FROM sysindexes

			WHERE indid = 255

				and id = @id

UPDATE #tbl_sizes

	set data = @pages

		WHERE objid = @id





/* index: sum(used) where indid in (0, 1, 255) - data */

UPDATE #tbl_sizes

	SET indexp = (SELECT sum(used)

			FROM sysindexes

			WHERE indid in (0, 1, 255)

			and id = @id)

			   - data

				WHERE objid = @id



/* unused: sum(reserved) - sum(used) where indid in (0, 1, 255) */

UPDATE #tbl_sizes

	SET unused = reserved

		- (SELECT sum(used)

			FROM sysindexes

				WHERE indid in (0, 1, 255)

					and id = @id)

		WHERE objid = @id



UPDATE #tbl_sizes

	SET ROWS = i.rows

		FROM sysindexes i

			WHERE i.indid < 2

				and i.id = @id

				and objid = @id



FETCH NEXT FROM c_tables

	INTO @id

END





SELECT TOP  10

	Table_Name = (SELECT LEFT(NAME,25) FROM sysobjects WHERE id = objid),

	rows = convert(CHAR(11), rows),

	reserved_KB = ltrim(str(reserved * d.low / 1024.,15,0) + ' ' + 'KB'),

	data_KB = ltrim(str(data * d.low / 1024.,15,0) + ' ' + 'KB'),

	index_size_KB = ltrim(str(indexp * d.low / 1024.,15,0) + ' ' + 'KB'),

	unused_KB = ltrim(str(unused * d.low / 1024.,15,0) + ' ' + 'KB')

		

FROM	#tbl_sizes, master.dbo.spt_values d

WHERE 	d.number = 1

and 	d.type = 'E'

ORDER BY reserved desc



DROP TABLE #tbl_sizes

CLOSE c_tables

DEALLOCATE  c_tables





======================================================================

Insert Generator - Generates inserts from a simple select query-------

======================================================================



SET QUOTED_IDENTIFIER OFF 

GO

SET ANSI_NULLS ON 

GO



drop   PROC InsertGenerator

go



CREATE PROC InsertGenerator

(@tableName varchar(100)) as



--Declare a cursor to retrieve column specific information for the specified table

DECLARE cursCol CURSOR FAST_FORWARD FOR 

SELECT column_name,data_type FROM information_schema.columns WHERE table_name = @tableName

OPEN cursCol

DECLARE @string nvarchar(3000) --for storing the first half of INSERT statement

DECLARE @stringData nvarchar(3000) --for storing the data (VALUES) related statement

DECLARE @dataType nvarchar(1000) --data types returned for respective columns

SET @string='INSERT '+@tableName+'('

SET @stringData=''



DECLARE @colName nvarchar(50)



FETCH NEXT FROM cursCol INTO @colName,@dataType



IF @@fetch_status<>0

	begin

	print 'Table '+@tableName+' not found, processing skipped.'

	close curscol

	deallocate curscol

	return

END



WHILE @@FETCH_STATUS=0

BEGIN

IF @dataType in ('varchar','char','nchar','nvarchar')

BEGIN

	--SET @stringData=@stringData+'''''''''+isnull('+@colName+','''')+'''''',''+'

	SET @stringData=@stringData+''''+'''+isnull('''''+'''''+'+@colName+'+'''''+''''',''NULL'')+'',''+'

END

ELSE

if @dataType in ('text','ntext') --if the datatype is text or something else 

BEGIN

	SET @stringData=@stringData+'''''''''+isnull(cast('+@colName+' as varchar(2000)),'''')+'''''',''+'

END

ELSE

IF @dataType = 'money' --because money doesn't get converted from varchar implicitly

BEGIN

	SET @stringData=@stringData+'''convert(money,''''''+isnull(cast('+@colName+' as varchar(200)),''0.0000'')+''''''),''+'

END

ELSE 

IF @dataType='datetime'

BEGIN

	--SET @stringData=@stringData+'''convert(datetime,''''''+isnull(cast('+@colName+' as varchar(200)),''0'')+''''''),''+'

	--SELECT 'INSERT Authorizations(StatusDate) VALUES('+'convert(datetime,'+isnull(''''+convert(varchar(200),StatusDate,121)+'''','NULL')+',121),)' FROM Authorizations

	--SET @stringData=@stringData+'''convert(money,''''''+isnull(cast('+@colName+' as varchar(200)),''0.0000'')+''''''),''+'

	SET @stringData=@stringData+'''convert(datetime,'+'''+isnull('''''+'''''+convert(varchar(200),'+@colName+',121)+'''''+''''',''NULL'')+'',121),''+'

  --                             'convert(datetime,'+isnull(''''+convert(varchar(200),StatusDate,121)+'''','NULL')+',121),)' FROM Authorizations

END

ELSE 

IF @dataType='image' 

BEGIN

	SET @stringData=@stringData+'''''''''+isnull(cast(convert(varbinary,'+@colName+') as varchar(6)),''0'')+'''''',''+'

END

ELSE --presuming the data type is int,bit,numeric,decimal 

BEGIN

	--SET @stringData=@stringData+'''''''''+isnull(cast('+@colName+' as varchar(200)),''0'')+'''''',''+'

	--SET @stringData=@stringData+'''convert(datetime,'+'''+isnull('''''+'''''+convert(varchar(200),'+@colName+',121)+'''''+''''',''NULL'')+'',121),''+'

	SET @stringData=@stringData+''''+'''+isnull('''''+'''''+convert(varchar(200),'+@colName+')+'''''+''''',''NULL'')+'',''+'

END



SET @string=@string+@colName+','



FETCH NEXT FROM cursCol INTO @colName,@dataType

END

DECLARE @Query nvarchar(4000)



SET @query ='SELECT '''+substring(@string,0,len(@string)) + ') VALUES(''+ ' + substring(@stringData,0,len(@stringData)-2)+'''+'')'' FROM '+@tableName

exec sp_executesql @query

--select @query



CLOSE cursCol

DEALLOCATE cursCol





GO

SET QUOTED_IDENTIFIER OFF 

GO

SET ANSI_NULLS ON 

GO

======================================================================



/* 	

	--------------------------------------------------------------------------------------------

	Data warehouse transaction_log script - Created by Robert Knight 10-dec-2006----------------

	This script uses a cursor to loop through all the databases and truncate the transaction log

	for each database - currently if you run this in the master database it will ---------------

	truncate and shrink every DB logfile that is not in the list specified----------------------

	--------------------------------------------------------------------------------------------

*/



======================================================================

	

SET QUOTED_IDENTIFIER OFF

USE MASTER

GO



DECLARE @dataname varchar(30)

DECLARE @dataname_header varchar(75)

DECLARE translog_cursor CURSOR FOR SELECT name FROM sysdatabases

WHERE NAME NOT IN ('master', 'pubs', 'tempdb', 'model' , 'RFCDBA', 'MSDB')



OPEN translog_cursor



FETCH NEXT FROM translog_cursor INTO @dataname



WHILE (@@fetch_status <> -1)

BEGIN

IF (@@fetch_status = -2)

BEGIN

FETCH NEXT FROM translog_cursor INTO @dataname

CONTINUE

END

SELECT @dataname_header = "Database " + RTRIM(UPPER(@dataname))

PRINT " "

PRINT @dataname_header

EXEC("BACKUP LOG " + @dataname + " WITH TRUNCATE_ONLY")

EXEC("DBCC SHRINKDATABASE (" + @dataname + ",TRUNCATEONLY)")

FETCH NEXT FROM translog_cursor INTO @dataname

END



DEALLOCATE translog_cursor

PRINT ""

PRINT " "

PRINT "Free space removed and transaction log truncated for each development database"











======================================================================



--TRIGGER to see if any new Jobs have been created run or updated ---

-- --------------------------------------------------------------------

USE [msdb]

GO



/****** Object:  Trigger [dbo].[tr_SysJobs_enabled]    Script Date: 05/17/2013 15:02:28 ******/

SET ANSI_NULLS ON

GO



SET QUOTED_IDENTIFIER ON

GO



CREATE TRIGGER [dbo].[tr_SysJobs_enabled]  

ON [dbo].[sysjobs]  

FOR UPDATE AS  

----------------------------------------------------------------------------  

-- Object Type : Trigger  

-- Object Name : msdb..tr_SysJobs_enabled  

-- Description : trigger to email DBA team when a job is enabled or disabled  

-- Author :  Capita SQL DBA 

-- Date : 17/05/2013

----------------------------------------------------------------------------  

SET NOCOUNT ON  



DECLARE @UserName VARCHAR(50),  

@HostName VARCHAR(50),  

@JobName VARCHAR(100),  

@DeletedJobName VARCHAR(100),  

@New_Enabled INT,  

@Old_Enabled INT,  

@Bodytext VARCHAR(200),  

@SubjectText VARCHAR(200), 

@Servername VARCHAR(50) 



SELECT @UserName = SYSTEM_USER, @HostName = HOST_NAME()  

SELECT @New_Enabled = Enabled FROM Inserted  

SELECT @Old_Enabled = Enabled FROM Deleted  

SELECT @JobName = Name FROM Inserted  

SELECT @Servername = @@servername 



-- check if the enabled flag has been updated. 

IF @New_Enabled <> @Old_Enabled  

BEGIN  



  IF @New_Enabled = 1  

  BEGIN  

    SET @bodytext = 'User: '+@username+' from '+@hostname+

        ' ENABLED SQL Job ['+@jobname+'] at '+CONVERT(VARCHAR(20),GETDATE(),100)  

    SET @subjecttext = @Servername+' : ['+@jobname+

        '] has been ENABLED at '+CONVERT(VARCHAR(20),GETDATE(),100)  

  END  



  IF @New_Enabled = 0  

  BEGIN  

    SET @bodytext = 'User: '+@username+' from '+@hostname+

        ' DISABLED SQL Job ['+@jobname+'] at '+CONVERT(VARCHAR(20),GETDATE(),100)  

    SET @subjecttext = @Servername+' : ['+@jobname+

        '] has been DISABLED at '+CONVERT(VARCHAR(20),GETDATE(),100)  

  END  



  SET @subjecttext = 'SQL Job on ' + @subjecttext  



  -- send out alert email 

  EXEC msdb.dbo.sp_send_dbmail  

  @profile_name = 'SQL Server DBA', --<<< insert your Mail Profile here 

  @recipients = 'robert.knight@ventura-uk.com', --<<< insert your team email here 

  @body = @bodytext,  

  @subject = @subjecttext  



END 

GO



------------------------------------------------------------------------------------

------------------------------------------------------------------------------------

==== Lost the SA Password or Cannot Login to SQL, Access Problems === 

---------------------------------------------------------------------

1# Don't Panic 

2# Stop the SQL server using the Configuration tool

3# add the Startup Parameter -m

4# restart the SQL server 

5# 'Run as Administrator' Fire Up Enterprise Manager 

6# connect as [NT AUTHORITY\SYSTEM] to SQL server 











