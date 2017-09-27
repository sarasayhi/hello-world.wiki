public interface CrossingInfoRepository extends PagingAndSortingRepository<CrossingInfo, Long>  {
	
	@Query(value = "select c.id from CrossingInfo c where c.indexCode = :indexCode")
	Integer getByIndexCode(@Param("indexCode") String indexCode);
	
	@Query(value = "select c from CrossingInfo c where c.gbIndexCode is not null")
	List<CrossingInfo> getCrossWithGbIndexCodeIsNotNull();
	
	
	@Query(value = "select "
			+ "c.id, "
			+ "c.name, "
			+ "c.controlUnitIndexCode, "
			+ "c.gbIndexCode, "
			+ "c.crossingCategory, "
			+ "c.crossingStatus, "
			+ "c.crossingPosition, "
			+ "c.crossingPlaceCode, "
			+ "c.crossingOrgCode, "
			+ "c.activeTime "
			+ "from CrossingInfo c where c.controlUnitIndexCode = :controlUnitIndexCode")
	List<CrossingInfo> getByControlUnitIndexCode(@Param("controlUnitIndexCode") String controlUnitIndexCode);
	
	@Query(value = "select count(c.id) from CrossingInfo c where c.controlUnitIndexCode = :controlUnitIndexCode")
	Long countByControlUnitIndexCode(@Param("controlUnitIndexCode") String controlUnitIndexCode);
	
	@Query(value = "select count(c.id) from CrossingInfo c where c.controlUnitIndexCode = :controlUnitIndexCode and c.name like %:name%")
	Long countByControlUnitIndexCodeAndName(@Param("controlUnitIndexCode") String controlUnitIndexCode, @Param("name") String name);
	
	@Query(value = "select count(c.id) from CrossingInfo c where c.controlUnitIndexCode = :controlUnitIndexCode and c.gbIndexCode = :gbIndexCode")
	Long countByControlUnitIndexCodeAndGbIndexCode(@Param("controlUnitIndexCode") String controlUnitIndexCode, @Param("gbIndexCode") String gbIndexCode);
	
	@Query(value = "select count(c.id) from CrossingInfo c where c.gbIndexCode = :gbIndexCode")
	Long countByGbIndexCode( @Param("gbIndexCode") String gbIndexCode);
	
	@Query(value = "select count(c.id) from CrossingInfo c where c.name like %:name%")
	Long countByName( @Param("name") String name);
	
	
	@Query(value = "select c from CrossingInfo c where c.controlUnitIndexCode = :controlUnitIndexCode")
    List<CrossingInfo> getByControlUnitIndexCodeAndPage(@Param("controlUnitIndexCode") String controlUnitIndexCode, 
    		Pageable pageable);
	
	@Query(value = "select c from CrossingInfo c where c.controlUnitIndexCode = :controlUnitIndexCode and c.gbIndexCode = :gbIndexCode")
	List<CrossingInfo> getByControlUnitIndexCodeAndGbIndexCode(@Param("controlUnitIndexCode") String controlUnitIndexCode,
			@Param("gbIndexCode") String gbIndexCode,Pageable pageable);
	
	@Query(value = "select c from CrossingInfo c where c.controlUnitIndexCode = :controlUnitIndexCode and c.name like %:name%")
	List<CrossingInfo> getByControlUnitIndexCodeAndName(@Param("controlUnitIndexCode") String controlUnitIndexCode,
			@Param("name") String name,Pageable pageable);
	
	@Query(value = "select c from CrossingInfo c where c.gbIndexCode = :gbIndexCode")
	List<CrossingInfo> getByGbIndexCode(@Param("gbIndexCode") String gbIndexCode,Pageable pageable);
	
	@Query(value = "select c from CrossingInfo c where c.name like %:name%")
	List<CrossingInfo> getByName(@Param("name") String name,Pageable pageable);
	
	@Modifying 
	@Query(value="update CrossingInfo c "
			+ "set c.gbIndexCode = :gbIndexCode, "
			+ "c.crossingCategory = :crossingCategory, "
			+ "c.crossingStatus = :crossingStatus, "
			+ "c.crossingPosition = :crossingPosition, "
			+ "c.crossingPlaceCode = :crossingPlaceCode, "
			+ "c.crossingOrgCode = :crossingOrgCode, "
			+ "c.activeTime = :activeTime "
			+ "where c.id = :id")
	void updateCrossingInfo(@Param("gbIndexCode") String gbIndexCode, @Param("crossingCategory") Integer crossingCategory,
			@Param("crossingStatus") Integer crossingStatus, @Param("crossingPosition") String crossingPosition,
			@Param("crossingPlaceCode") String crossingPlaceCode, @Param("crossingOrgCode") String crossingOrgCode,
			@Param("activeTime") Date activeTime, @Param("id") Long id);
}
@Component("crossingInfoService")
@Transactional
public class CrossingInfoServiceImpl implements CrossingInfoService{
	
	@Resource
	private CrossingInfoRepository crossingInfoRepository;
	@Resource
	private DataDictionaryRespository dataDictionaryRepository;

	@Override
	public List<TollgateDTO> queryCrossingInfo(String controlUnitIndexCode, Integer pageNo, Integer limit) {

		//查询组织机构对应的卡口信息
		Sort sort = new Sort(Direction.ASC,"id");	
		Pageable pageable = new PageRequest(pageNo,limit,sort);
		List<CrossingInfo> crossingInfos = crossingInfoRepository.getByControlUnitIndexCodeAndPage(controlUnitIndexCode, pageable);
		List<TollgateDTO> tollgateDTOs = new ArrayList<TollgateDTO>();
		TollgateDTO tollgateDTO = null;
		CrossingInfo crossingInfo = null;
		Iterator<CrossingInfo> iterator = crossingInfos.iterator();
		while(iterator.hasNext()) {
			crossingInfo = iterator.next();
			tollgateDTO = convertCrossingInfo(crossingInfo);
			tollgateDTOs.add(tollgateDTO);
		}
		return tollgateDTOs;
	}

	@Override
	public Long queryCrossingInfoCount(String controlUnitIndexCode) {
		//获取卡口总数
		Long total = crossingInfoRepository.countByControlUnitIndexCode(controlUnitIndexCode);
		return total;
	}

	@Override
	public TollgateDTO queryCrossingInfoById(Long crossingId) {
        //根据ID获取卡口信息
		CrossingInfo crossingInfo = crossingInfoRepository.findOne(crossingId);
		TollgateDTO tollgateDTO = convertCrossingInfo(crossingInfo);
		return tollgateDTO;
	}
	
	/**
	 * 将crossingInfo转换成tollgateDTO对象 
	 */
	private TollgateDTO convertCrossingInfo(CrossingInfo crossingInfo) {
		TollgateDTO tollgateDTO = new TollgateDTO();
		tollgateDTO.setId(crossingInfo.getId());
		tollgateDTO.setControlUnitIndexCode(crossingInfo.getControlUnitIndexCode());
		tollgateDTO.setCrossingCategory(crossingInfo.getCrossingCategory());
		if (null != crossingInfo.getCrossingCategory()) {
			DataDictionary dataDictionary = dataDictionaryRepository.queryDataDictionaryByGroup(KapuServerConst.DATA_DICTIONARY_GROUP_CATEGORY, 
					crossingInfo.getCrossingCategory());
			if (null != dataDictionary) {
				tollgateDTO.setCrossingCategoryName(dataDictionary.getName());
			} else {
				tollgateDTO.setCrossingCategoryName("");
			}
		} else {
			tollgateDTO.setCrossingCategoryName("");
		}
		tollgateDTO.setCrossingStatus(crossingInfo.getCrossingStatus());
		if (null != crossingInfo.getCrossingStatus()) {
			DataDictionary dataDictionary = dataDictionaryRepository.queryDataDictionaryByGroup(KapuServerConst.DATA_DICTIONARY_GROUP_CROSS_STATUS, 
					crossingInfo.getCrossingStatus());
			if (null != dataDictionary) {
				tollgateDTO.setCrossingStatusName(dataDictionary.getName());
			} else {
				tollgateDTO.setCrossingStatusName("");
			}
		} else {
			tollgateDTO.setCrossingStatusName("");
		}
		if (StringUtils.isNotBlank(crossingInfo.getCrossingOrgCode())) {
			tollgateDTO.setCrossingOrgCode(crossingInfo.getCrossingOrgCode());
		} else {
			tollgateDTO.setCrossingOrgCode("");
		}
		if (StringUtils.isNotBlank(crossingInfo.getCrossingPlaceCode())) {
			tollgateDTO.setCrossingPlaceCode(crossingInfo.getCrossingPlaceCode());
		} else {
			tollgateDTO.setCrossingPlaceCode("");
		}
		if (StringUtils.isNotBlank(crossingInfo.getCrossingPosition())) {
			tollgateDTO.setCrossingPosition(crossingInfo.getCrossingPosition());
		} else {
			tollgateDTO.setCrossingPosition("");
		}
		if (StringUtils.isNotBlank(crossingInfo.getGbIndexCode())) {
			tollgateDTO.setGbIndexCode(crossingInfo.getGbIndexCode());
		} else {
			tollgateDTO.setGbIndexCode("");
		}
		if (null != crossingInfo.getActiveTime()) {
			tollgateDTO.setActiveTime(CommonFun.dateTimeToStr(crossingInfo.getActiveTime()));
		} else {
			tollgateDTO.setActiveTime("");
		}
		tollgateDTO.setName(crossingInfo.getName());
		tollgateDTO.setLaneNum(crossingInfo.getLaneNum());
		return tollgateDTO;
	}

	@Override
	public void saveCrossingInfo(TollgateDTO tollgateDTO) {
		//更新卡口信息
		String gbIndexCode = tollgateDTO.getGbIndexCode();
		Date activeTime = null;
		if (StringUtils.isNotBlank(tollgateDTO.getCrossingPlaceCode())) {
			if (StringUtils.isBlank(gbIndexCode) || gbIndexCode.length() < 20) {
				gbIndexCode = buildGbIndexCode(tollgateDTO.getCrossingPlaceCode(),tollgateDTO.getId().intValue());
			}
		}
		if (StringUtils.isNotBlank(tollgateDTO.getActiveTime())) {
			activeTime = CommonFun.strParseDate(tollgateDTO.getActiveTime());
		}
		crossingInfoRepository.updateCrossingInfo(gbIndexCode, 
				tollgateDTO.getCrossingCategory(), tollgateDTO.getCrossingStatus(), tollgateDTO.getCrossingPosition(), 
				tollgateDTO.getCrossingPlaceCode(), tollgateDTO.getCrossingOrgCode(), 
				activeTime, tollgateDTO.getId());
		
	}
	
	/**
	 * 生成国标编码
	 * @param placeCode 行政区划
	 * @param crossId 卡口ID
	 * @return String gb28181code 
	 */
	private String buildGbIndexCode(String placeCode, Integer crossId) {
		StringBuilder indexCode = new StringBuilder();
		if(StringUtils.length(placeCode) <= 8){
			indexCode.append(placeCode);
			int number = 8 - StringUtils.length(placeCode);
			String sequence = String.format("%0"+number+"d", crossId);
			if (number > 0) {
				indexCode.append(sequence.substring(sequence.length() - number, sequence.length()));
			}
		}else{
			indexCode.append(placeCode.substring(0, 8));
		}
		indexCode.append("05121");
		int serialNumber = crossId + 1;
		if(StringUtils.length(serialNumber + "") > 7){
			indexCode.append(StringUtils.substring(serialNumber + "", StringUtils.length(serialNumber + "") - 7));
		}else{
			indexCode.append(String.format("%07d", serialNumber));
		}
		return indexCode.toString();
	}

	@Override
	public List<TollgateDTO> queryCrossingInfo(String controlUnitIndexCode, String name, Integer pageNo,
			Integer limit) {
		Sort sort = new Sort(Direction.ASC,"id");	
		Pageable pageable = new PageRequest(pageNo,limit,sort);
		List<CrossingInfo> crossingInfos = crossingInfoRepository.getByControlUnitIndexCodeAndName(controlUnitIndexCode, name, pageable);
		Iterator<CrossingInfo> iterator = crossingInfos.iterator();
		List<TollgateDTO> tollgateDTOs = new ArrayList<TollgateDTO>();
		TollgateDTO tollgateDTO = null;
		while (iterator.hasNext()) {
			tollgateDTO = convertCrossingInfo(iterator.next());
			tollgateDTOs.add(tollgateDTO);
		}
		return tollgateDTOs;
	}

	@Override
	public List<TollgateDTO> queryCrossingInfo(String controlUnitIndexCode, String gbIndexCode, String name,
			Integer pageNo, Integer limit) {
		Sort sort = new Sort(Direction.ASC,"id");	
		Pageable pageable = new PageRequest(pageNo,limit,sort);
		List<CrossingInfo> crossingInfos = crossingInfoRepository.getByControlUnitIndexCodeAndGbIndexCode(
				controlUnitIndexCode, gbIndexCode, pageable);
		Iterator<CrossingInfo> iterator = crossingInfos.iterator();
		List<TollgateDTO> tollgateDTOs = new ArrayList<TollgateDTO>();
		TollgateDTO tollgateDTO = null;
		while (iterator.hasNext()) {
			tollgateDTO = convertCrossingInfo(iterator.next());
			tollgateDTOs.add(tollgateDTO);
		}
		return tollgateDTOs;
	}

	@Override
	public List<TollgateDTO> queryCrossingInfo(Integer pageNo, Integer limit, String name) {
		Sort sort = new Sort(Direction.ASC,"id");	
		Pageable pageable = new PageRequest(pageNo,limit,sort);
		List<CrossingInfo> crossingInfos = crossingInfoRepository.getByName(name, pageable);
		Iterator<CrossingInfo> iterator = crossingInfos.iterator();
		List<TollgateDTO> tollgateDTOs = new ArrayList<TollgateDTO>();
		TollgateDTO tollgateDTO = null;
		while (iterator.hasNext()) {
			tollgateDTO = convertCrossingInfo(iterator.next());
			tollgateDTOs.add(tollgateDTO);
		}
		return tollgateDTOs;
	}

	@Override
	public List<TollgateDTO> queryCrossingInfo(Integer pageNo, Integer limit, String gbIndexCode, String name) {
		Sort sort = new Sort(Direction.ASC,"id");	
		Pageable pageable = new PageRequest(pageNo,limit,sort);
		List<CrossingInfo> crossingInfos = crossingInfoRepository.getByGbIndexCode(gbIndexCode, pageable);
		Iterator<CrossingInfo> iterator = crossingInfos.iterator();
		List<TollgateDTO> tollgateDTOs = new ArrayList<TollgateDTO>();
		TollgateDTO tollgateDTO = null;
		while (iterator.hasNext()) {
			tollgateDTO = convertCrossingInfo(iterator.next());
			tollgateDTOs.add(tollgateDTO);
		}
		return tollgateDTOs;
	}

	@Override
	public Long queryCrossingInfoCountByName(String controlUnitIndexCode, String name) {
		Long total = crossingInfoRepository.countByControlUnitIndexCodeAndName(controlUnitIndexCode, name);
		return total;
	}

	@Override
	public Long queryCrossingInfoCountByGbIndexCode(String controlUnitIndexCode, String gbIndexCode, String name) {
		Long total = crossingInfoRepository.countByControlUnitIndexCodeAndGbIndexCode(controlUnitIndexCode, gbIndexCode);
		return total;
	}

	@Override
	public Long queryCrossingInfoCountByName(String name) {
		Long total = crossingInfoRepository.countByName(name);
		return total;
	}

	@Override
	public Long queryCrossingInfoCountByGbIndexCode(String gbIndexCode, String name) {
		Long total = crossingInfoRepository.countByGbIndexCode(gbIndexCode);
		return total;
	}

	@Override
	public List<TollgateDTO> queryCrossingInfo(Integer pageNo, Integer limit) {
		Sort sort = new Sort(Direction.ASC,"id");	
		Pageable pageable = new PageRequest(pageNo,limit,sort);
		Page<CrossingInfo> crossingInfos = crossingInfoRepository.findAll(pageable);
		Iterator<CrossingInfo> iterator = crossingInfos.iterator();
		List<TollgateDTO> tollgateDTOs = new ArrayList<TollgateDTO>();
		TollgateDTO tollgateDTO = null;
		while (iterator.hasNext()) {
			tollgateDTO = convertCrossingInfo(iterator.next());
			tollgateDTOs.add(tollgateDTO);
		}
		return tollgateDTOs;
	}

	@Override
	public Long queryCrossingInfoCount() {
		Long total = crossingInfoRepository.count();
		return total;
	}

}

